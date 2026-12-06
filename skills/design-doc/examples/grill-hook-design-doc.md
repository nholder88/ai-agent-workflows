# Grill hook

Status: draft 1, 6 December 2026. Owner: the Loop asks. The Control API records the answer. Any client may answer.
Depends on: `event-envelope.md`, `feature-run-state.md`, `commands.md`, `store-seam.md`.
Source: this filled doc follows `templates/design-doc/design-doc.md`, using the Autocode grill hook contract as the example.

## Glossary

| Noun | Meaning |
|---|---|
| Loop | The process that runs a Feature Run and asks grill questions. |
| Store | The shared SQLite database that holds events, questions, and run state. |
| Control API | The command endpoint that records answers and other run commands. |
| Monitor | The read module that serves queries and the event stream. |
| Feature Run | One attempt to deliver a feature, with its own run id and state. |
| Grill question | A question the Loop asks before it can continue the run. |
| Question | The stored row for a grill or clarification question. |
| AnswerGrillQuestion | The one command every client uses to answer a Question. |
| IDE agent | The assistant in the editor that can list and answer questions. |
| UI | The web client that shows a question banner and an answer button. |
| CLI | The command-line client (`sdlc questions`, `sdlc answer`). |
| Actor | The person or agent recorded on a command. |
| command_id | The idempotency key on a command. |
| source | Where the answer came from: `ide`, `ui`, or `cli`. |

## Context

Title: Ask and answer

```mermaid
sequenceDiagram
  participant L as Loop
  participant S as Store
  participant A as Control API
  participant U as UI
  participant I as IDE agent
  L->>S: asked event, question open
  U->>A: AnswerGrillQuestion
  A->>S: guarded update, answered event
  A-->>U: accepted
  I->>A: AnswerGrillQuestion
  A-->>I: rejected, already_answered
  L->>S: read answer
  S-->>L: answered event
  L->>L: resume
```

Caption: The Loop writes a Question to the Store and waits. The first valid AnswerGrillQuestion wins.
Shape key: participants are the Loop, Store, Control API, and the clients.

- Contract: `AnswerGrillQuestion` is the same command for every client.
- Tradeoff: first answer wins, so the second client must show who already answered.

The Loop asks once, waits in `waiting_for_answer`, reads the Store every 5 seconds, and never contacts a client. The UI, the IDE agent, and the CLI send the same command, and the first valid answer wins; a later one gets `already_answered` with who answered, from where, and what they chose.

## Question lifecycle

Title: Question status

```mermaid
stateDiagram-v2
  direction LR
  [*] --> open: asked
  open --> answered: first valid answer
  open --> timed_out: deadline passes
  open --> cancelled: run halted
  answered --> [*]
  timed_out --> [*]
  cancelled --> [*]
```

Caption: A Question moves once from open to a single end state.
Shape key: states are open, answered, timed_out, and cancelled.

- Contract: the guarded update in the store seam makes a double answer safe.
- Tradeoff: a resumed run asks again with a new `question_id`. The old Question stays cancelled.

`questions.status` moves once, from `open` to a single end state, and never moves again. A halted run that resumes asks the same Question again with a new `question_id`.

## The command

Title: AnswerGrillQuestion checks

```mermaid
flowchart TD
  in["AnswerGrillQuestion"] --> k{"command_id seen?"}
  k -->|yes| dup["return first result"]
  k -->|no| f{"Actor allowed?"}
  f -->|no| fb["rejected: forbidden"]
  f -->|yes| q{"Question status?"}
  q -->|answered| aa["rejected: already_answered"]
  q -->|timed_out or cancelled| qc["rejected: question_closed"]
  q -->|missing| nf["rejected: not_found"]
  q -->|open| v{"Choice valid?"}
  v -->|no| ic["rejected: invalid_choice"]
  v -->|yes| ok["accepted: answered event written"]
```

Caption: The Control API accepts the first valid answer and rejects the rest with a reason.
Shape key: the rounded box is the command, diamonds are checks, squares are results.

- Contract: `command_id` is the idempotency key. A retry returns the first result.
- Tradeoff: one command with a `source` field, so the IDE tool has no special rights.

| Arg | Type | Rule |
|---|---|---|
| `question_id` | string | Required. |
| `choice` | option key | Required unless `text` is set. |
| `text` | string, up to 4000 characters | Needed when `allow_free_text` is true and no choice fits. |
| `actor` | `id`, `kind` | A person id from the allowed actor list, or an agent id. |
| `source` | `ide`, `ui`, `cli` | Recorded with the answer. |
| `command_id` | UUID | The idempotency key. |
| `confirmed_by_human` | boolean | Required true when `actor.kind` is `agent`. See Safety rules. |

| Event | Fields |
|---|---|
| `grill.question.asked` | `question_id`, `run_id`, `feature_id`, `kind` (`grill` or `clarification`), `text`, `options[]` (`key`, `label`), `allow_free_text`, `asked_at`, `deadline_at` |
| `grill.question.answered` | `question_id`, `choice` (an option `key` or null), `text` (free text or null), `answered_by`, `source` (`ide`, `ui`, `cli`), `answered_at`, `command_id` |
| `grill.question.timed_out` | `question_id`, `deadline_at` |
| `grill.question.cancelled` | `question_id`, `reason` (`halted`, `run_failed`) |

The text of a Question is shown as plain text, and a client never renders it as markup that can run code. `options` may be empty if `allow_free_text` is true.

## IDE side and UI side

Title: Clients reach one command

```mermaid
flowchart LR
  subgraph ide["IDE"]
    ag["IDE agent"] --> mcp["MCP tool<br/>answer_grill_question"]
  end
  subgraph ui["Web UI"]
    ban["Question banner"] --> btn["Answer button"]
  end
  cli["CLI<br/>sdlc answer"] --> cmd
  mcp --> cmd["AnswerGrillQuestion"]
  btn --> cmd
  cmd --> api["Control API"]
```

Caption: The IDE agent, the UI, and the CLI are thin wrappers over the same command.
Shape key: dashed zones are clients. The square on the right is the Control API.

- Contract: MCP tools `list_pending_questions` and `answer_grill_question` wrap existing queries and the command.
- Tradeoff: wrappers add `source` and `command_id` only. None adds logic of its own.

| Client | Finds a Question | Sends an answer |
|---|---|---|
| IDE agent | MCP tool `list_pending_questions` calls `ListPendingQuestions`. The agent can also poll it. | MCP tool `answer_grill_question`, a wrapper over the command. |
| Web UI | A banner on the run page and a pending list. It follows `StreamEvents`. | Answer button, a wrapper over the command. |
| CLI | `sdlc questions` calls `ListPendingQuestions`. | `sdlc answer <question_id> <choice>`. |

A client that loses the race shows the `already_answered` detail, such as "Answered in the UI by Nigel at 14:02 (America/New_York)". When the UI answers, the IDE agent sees `grill.question.answered` on its next poll and drops the Question.

## Waiting, timeout and halt

Title: Wait, timeout, and resume

```mermaid
flowchart TD
  w["waiting_for_answer"] --> a{"What comes first?"}
  a -->|answer| r["running"]
  a -->|deadline| t["timed_out<br/>then halted"]
  a -->|HaltRun| h["cancelled<br/>then halted"]
  t --> rs{"ResumeRun"}
  h --> rs
  rs --> n["new question asked"]
```

Caption: If no answer arrives before the deadline, or the run is halted, the Question closes and the run stops.
Shape key: squares are Feature Run or Question states. Diamonds are waits.

- Contract: deadline is `asked_at` plus `question_timeout_hours`. The Pack default is 48 hours.
- Tradeoff: a timeout then a halt is a visible end. A person may return to a halted run.

The Loop is idle while it waits, so no process holds a Driver open and the wait costs nothing in tokens. The Loop checks the deadline when it wakes, and if it was stopped across the deadline the next start writes `timed_out` first.

## Safety rules

Title: Who may answer

```mermaid
flowchart LR
  ag["Agent actor"] --> g{"confirmed_by_human?"}
  g -->|no| no["rejected: forbidden"]
  g -->|yes| ok["Allowed, flag in audit"]
  hu["Human actor"] --> ok2["Allowed"]
```

Caption: An agent may answer only when a person confirmed the answer.
Shape key: squares are actors or results. The diamond is the confirmation check.

- Contract: `grill.agent_may_answer` is false by default.
- Tradeoff: before login exists, the allowed actor list holds the id from a local config file.

The audit event keeps `actor.kind` and the confirmation flag. Question text and answer text are data, and they never become commands, shell input, or file paths.

## Contracts

| Contract | Producer | Consumer | Transport | Status |
|---|---|---|---|---|
| `grill.question.asked` | Loop | Monitor, UI, IDE agent, CLI | Event log, stream | proposed |
| `AnswerGrillQuestion` | UI, IDE agent, CLI | Control API | `POST /v1/commands` | proposed |
| `grill.question.answered` | Control API | Loop, Monitor, clients | Event log | proposed |
| `grill.question.timed_out`, `grill.question.cancelled` | Loop | Monitor, clients | Event log | proposed |
| `ListPendingQuestions`, `GetQuestion` | Monitor | UI, IDE agent, CLI | HTTP GET | proposed |
| MCP tools `list_pending_questions`, `answer_grill_question` | IDE side adapter | IDE agent | MCP | proposed |
| `questions` row and guarded update | Loop, Control API | all | Store seam `transition` | proposed |

## Reuse check

| Candidate | Already exists? | Where | Decision |
|---|---|---|---|
| Answer command per client | no, on purpose | One command in `commands.md` | reuse: one `AnswerGrillQuestion` with a `source` field |
| List and get Question | partial | Proposed in `queries.md` | extend those queries; do not add a second read path |
| Guarded status update | yes | `store-seam.md` `transition` | reuse |
| Event envelope and ids | yes | `event-envelope.md` | reuse; this doc only adds four event types |
| New store for questions | no | Shared Store at `/data` | reuse the shared Store. Do not add a second database |

No new service is introduced. The IDE, UI, and CLI wrappers add `source` and `command_id` only.

## Options and tradeoffs

| Option | For | Against |
|---|---|---|
| A. Loop holds a prompt open and a client replies to it | Feels direct. | Needs a live connection to the Loop. Fails on a closed laptop or a remote host. |
| B. Loop writes the Question and waits on the Store (chosen) | Works on any host. Survives restarts. | A small read every 5 seconds while waiting. |
| C. Last answer wins | No rejections. | Two people can send the Loop in opposite directions. |
| D. First answer wins (chosen) | One clear result. Easy to audit. | The second client sees a rejection and must show it well. |
| E. Separate IDE and UI commands | Each client fits its own needs. | Two contracts that drift. |
| F. One command with a `source` field (chosen) | One contract, one audit shape. | The IDE tool cannot have special rights. |
| G. No timeout | Never loses a run. | A run waits forever and the Monitor looks stuck. |
| H. Timeout then halt (chosen) | Visible end. Resume is one command. | A person may return to a halted run. |

Decision: B, D, F and H. The answer path is the same for every client, and the Loop never waits on a connection.

## Found issues and out of scope

| Issue | Why it is an issue | Proposed action | Blocks this work? | Needs a design doc? |
|---|---|---|---|---|
| Where the Loop runs | Hosting is still an open discussion. These contracts must not assume a laptop, a container, or the cloud. | Keep host assumptions out of this doc. Use the hosts appendix when that talk happens. | no | yes, later |
| Login is not built | Commands still need an Actor. | Use a local actor id checked against an allowed list until login exists. | no | no |

## Open questions

- Is 48 hours the right wait before an unanswered Question halts the run?
- Until there is a login, is a local actor id checked against an allowed list enough?
