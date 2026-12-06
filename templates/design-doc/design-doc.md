# Design doc: [title]

Status: draft. Owner: [name]. Date: [date].
Depends on: [other docs or "none"].

## Engineering standards (Nigel, 6 December 2026)

These are Nigel's words, with only obvious typos fixed. Do not rewrite them. They stay at the top of this template so every design doc starts from the same rules. The same list lives in `standards/engineering.md`.

1. diagrams over essays - if you need to explain a process or flow draw it out, don't try to explain in words
2. use the domain language as much as possible, keep the nouns as focused as possible on the problem we are solving
3. Reuse and refactor - I don't want multiple services that do the same thing, I don't want to repeat a service in multiple projects either if we do something twice it needs to become a package or if not we need to clearly state why it needs to be reimplemented.
4. stay in scope - if you see an issue while working on something log an issue, with the issue why it is an issue and what you think should be done. If the resolution requires a wholesale refactor we need to document it instead of scope creep.
5. if we can't reproduce or verify via tests it's not done. Screenshots of work completed if it's UI related, screen recordings if it's a change to a feature or a process flow. The expectation I have is to be able to run playwright or something similar and see each feature's progression, to run unit tests and see validation of logic and bugs that are fixed. So in a unit test I expect to see a section/group called bugs and have them related to the feature that had an issue
6. project level documentation - orchestration each project needs a chief of staff that owns the domain the intent is that when I chat in that project I am talking with the domain expert that this application is serving.

## Filling rules

- Load the project domain brief first. Use its glossary nouns.
- Each section below opens with a Mermaid diagram (process, code flow, or seam), to the HLD standard in `nholder88/ai-agent-workflows#64`.
- Under the diagram, add one-line labels for the contracts and tradeoffs the section touches, then at most three sentences of prose. If you need more than three, the diagram is missing something.
- After the last flow section, fill the contracts table, the reuse check, and Options and tradeoffs with a decision line.
- Follow `standards/writing.md`.
- Remove this Filling rules section in a finished doc. Keep the six standards only in the template, not in every filled doc.
- A filled example is `skills/design-doc/examples/grill-hook-design-doc.md`.
- Repeat the flow section once per flow, lifecycle, or seam. Split a diagram that goes past the HLD node limit.

## Glossary

| Noun | Meaning |
|---|---|
| [noun] | [one plain line] |

## Context

Title: [diagram title]

```mermaid
flowchart LR
  a["[Noun A]"] --> b["[Noun B]"]
```

Caption: [one sentence].
Shape key: rounded box is a person, square is a service, cylinder is a store.

- [one-line label for a contract or tradeoff this section touches]
- [optional second label]

[At most three sentences.]

## [Flow, lifecycle, or seam name]

Title: [diagram title]

```mermaid
flowchart LR
  a["[Start]"] --> b["[End]"]
```

Caption: [one sentence].
Shape key: [short key, or "same as Context"].

- [one-line label]
- [optional second label]

[At most three sentences.]

## Contracts

| Contract | Producer | Consumer | Transport | Status |
|---|---|---|---|---|
| [name] | [who writes or sends] | [who reads or receives] | [event, command, HTTP, MCP, store] | proposed / accepted / existing |

## Reuse check

| Candidate | Already exists? | Where | Decision |
|---|---|---|---|
| [service, package, command, or skill] | yes / no / partial | [package, repo, or "none"] | reuse / extend / reimplement |

If the decision is reimplement, state why in one or two sentences under the table.

## Options and tradeoffs

| Option | For | Against |
|---|---|---|
| A. [option] | [why it helps] | [what it costs] |
| B. [option] (chosen) | [why it helps] | [what it costs] |

Decision: [the letters chosen]. [One or two sentences: what was picked and why.]

## Found issues and out of scope

| Issue | Why it is an issue | Proposed action | Blocks this work? | Needs a design doc? |
|---|---|---|---|---|
| [title] | [why] | [log issue / write a design doc / defer] | yes / no | yes / no |

If the table is empty, write "None".

## Open questions

- [question, with options when you have them]
