---
name: design-doc
description: >-
  Apply Nigel's engineering standards and write design docs to the shared
  template: diagrams first, domain glossary, reuse check, contracts table,
  and an options and tradeoffs section with a decision line. Also covers
  the definition of done and the project domain brief.
  USE FOR: design documents, recording tradeoffs, reuse checks, definition
  of done, project domain briefs, logging out-of-scope issues found mid-work.
  DO NOT USE FOR: system overviews, component breakdowns, threat models, or
  backlogs (use architecture-planning), implementation specs (use
  implementation-spec), writing tests (use test-backend-unit,
  test-frontend-unit, or test-e2e-ui), in-code docs (use
  code-documentation), user-facing wiki pages (use wiki-update).
argument-hint: 'Describe the design problem, or point me at a draft, to get a design doc in the shared template.'
phase: '2'
phase-family: design-doc
---

# Design Doc

This skill applies `standards/engineering.md` and writes design docs from `templates/design-doc/design-doc.md`. The definition of done and the project domain brief live in the same templates folder. Writing rules live in `standards/writing.md`.

This skill sits next to `architecture-planning` in phase 2. It has its own phase family so the output contract can differ from the architecture report.

## When to Use

- A design choice needs a short doc that leads with diagrams and ends with a decision.
- A project needs a domain brief so a chat in that repo talks to the domain expert for the app.
- Work is about to be called done and needs the verification checklist.
- An agent found a problem outside the current task and needs to log it without expanding scope.

## When Not to Use

- The work is a full system architecture, ADR set, threat model, or backlog. Use `architecture-planning`. Write any design doc chapter with this template.
- The work is a testable implementation spec with delta requirements and a task breakdown. Use `implementation-spec` after the design is chosen.
- The work is writing or running tests. Use `test-backend-unit`, `test-frontend-unit`, or `test-e2e-ui`, and apply `templates/design-doc/definition-of-done.md`.
- The work is only drawing or checking a diagram. Use the Mermaid diagram skill from issue #64 once it exists. Until then, follow the HLD rules summarized below.
- The work is in-code comments or a user-facing wiki page. Use `code-documentation` or `wiki-update`.

## Procedure

- Load the project's domain brief (a filled `templates/design-doc/domain-brief.md`) before writing or deciding.
- Put the domain glossary on the page first, or confirm the brief already has the nouns. Use only those nouns in diagrams, contracts, and issue titles.
- Draw the process, flow, or seam before writing prose. Use Mermaid and the HLD standard.
- Fill the contracts table and the reuse check. Name the existing package, or state why the work must be reimplemented.
- Fill Options and tradeoffs. End with one decision line: what was weighed, what was picked, and why.
- Keep each section to at most three sentences of prose under the diagram. If you need more, the diagram is missing something.
- If you find a problem outside the task, log an issue with why it is an issue and what you think should be done. If the fix is a wholesale refactor, write or point to a design doc. Do not pull that work into the current change.
- Check the definition of done before calling the work finished.
- Follow `standards/writing.md`.
- Self-review with the checklist in the Output Contract.

## Standards

The six standards in Nigel's own words are in `standards/engineering.md`. Load that file. Do not paraphrase them here.

### Design docs

Start from `templates/design-doc/design-doc.md`. Required sections, in order:

- Glossary of domain nouns, one plain line each.
- Context, opening with a diagram.
- One section per flow, lifecycle, or seam, each opening with a diagram.
- Contracts table (contract, producer, consumer, transport, status).
- Reuse check: name the existing package or service, or state why it must be reimplemented.
- Options and tradeoffs table, ending in a decision line.
- Found issues and out of scope: issues logged mid-work, with why and a proposed fix. Wholesale refactors are documented here, not folded into the current change.
- Open questions.

Filling rules:

- Each section opens with a diagram (process, code flow, or seam).
- Under the diagram: one-line labels for the tradeoffs and contracts that the section touches, then at most three sentences of prose.
- If a section needs more than three sentences, add or split a diagram.
- Labels, contract names, and issue titles use only glossary nouns.
- Follow `standards/writing.md`.

A filled example is `skills/design-doc/examples/grill-hook-design-doc.md`.

### Diagrams

Use Mermaid only, to the HLD standard approved on 6 December 2026 (issue #64). The diagram skill and Pack render script are not built yet. Until they are, follow these rules and treat fenced Mermaid blocks as drafts.

- Pick a level: L1 Context, L2 Containers, L3 Components, Flow, Data, or State. Stay within that level's node limit. Split the diagram rather than shrink the text.
- Every diagram has a title, a one-sentence caption, and a shape key.
- Node names are glossary nouns, at most three words.
- Every edge has a label of at most four words.
- Render with ELK (`layout: elk`), font size 16 px, `htmlLabels: false`. Do not use Mermaid's default dagre layout as the gate.
- No line through a box. No label over a box, a foreign line, or a zone title. Prefer left to right when zones are present. Top to bottom often draws a line across a zone title.
- Once the diagram skill exists, committed docs use `docs/diagrams/<level>-<slug>.mmd` and an embedded SVG. A fenced Mermaid block is a sketch, because GitHub draws it with dagre.

Do not copy the full HLD checker procedure into this skill. That belongs in the diagram skill from issue #64.

### Domain language

- The domain brief holds the project's noun list.
- Each design doc repeats the nouns it uses, with one plain line each.
- Prefer a noun from the problem being solved over a generic engineering word, when both would do.

### Reuse check

Before adding a service, package, or command, fill this table:

| Candidate | Already exists? | Where | Decision |
|---|---|---|---|
| [name] | yes / no / partial | [package, repo, or "none"] | reuse / extend / reimplement |

- If the same work exists in this project, reuse or extend it.
- If the same work exists in another of Nigel's projects, extract a package and use it in both, or state why this project must reimplement it.
- Do not stand up a second service that does the same thing.
- This rule applies to skills as well. Extend or reference an existing skill. Do not write a second procedure that overlaps one.

### Stay in scope

- Log a found problem as an issue: title, why it is an issue, and what you think should be done.
- Do not fix that problem in the current change unless it blocks the task.
- If the resolution is a wholesale refactor, write a design doc (or a short entry in Found issues that calls for one). Leave the current change in scope.
- Suggested issue fields: title, why, proposed action, blocks current work? (yes/no), needs a design doc? (yes/no).

### Definition of done

Use `templates/design-doc/definition-of-done.md`. The short rule: if it cannot be reproduced or verified by tests, it is not done.

- Unit tests cover the logic. Fixed bugs go in a group named `bugs`, tied to the feature that had the issue.
- Playwright, or a similar runner, shows each feature's progression.
- UI work includes screenshots of the completed work.
- A change to a feature or a process flow includes a screen recording.
- How to write the tests stays in `test-backend-unit`, `test-frontend-unit`, and `test-e2e-ui`. This skill only states the gate.

### Domain brief (chief of staff)

Use `templates/design-doc/domain-brief.md`. The brief is the domain expert's notes for the project: who the app serves, the glossary, scope, packages to reuse, and how work is handed off.

Standard 6 is still an open setup choice. The two options are listed in `standards/engineering.md`. Write the brief so either choice works. Do not invent a bot, and do not assume one already exists, until Nigel picks.

### Relation to other skills

| Skill | Overlap | Recommendation |
|---|---|---|
| `architecture-planning` | Its Design Documents section asks for user flows, screen notes, and Mermaid, in a longer prose form. It also owns system overviews, ADRs, threat models, and backlogs. | Extend. Point the Design Documents section at this template. Leave architecture docs, ADRs, and backlogs in `architecture-planning`. |
| `implementation-spec` | Design Decisions already record rationale, alternatives, and tradeoffs for the implementation path. | Reference. The design doc chooses the approach. The implementation spec then records how to build that approach. Do not merge the two. |
| `requirements-clarification`, `assumption-review` | They feed questions and risks into a design. | Reference. Run them before or beside the design doc. Do not absorb them. |
| `system-reconstruction` | Produces a context kit for an inherited app, including ontology nouns. | Reference. A later design doc uses those nouns. The reverse-engineering work stays in that skill. |
| Mermaid diagram skill (`#64`, not built) | Owns HLD layout, render, and the line-through-box checks. | Reference. This skill requires the standard. It does not restate the checker. |
| `test-backend-unit`, `test-frontend-unit` | Own unit test layout and examples. They have no `bugs` group yet. | Extend. Add a required `bugs` group, tied to the feature that had the issue, when a bug is fixed. Keep frameworks and file placement in those skills. |
| `test-e2e-ui` | Already uses Playwright, screenshots, and flow tests. | Extend. Require a run that shows each feature's progression, screenshots for UI work, and a screen recording for a feature or process flow change. Keep Playwright patterns in that skill. |
| `code-review` | Reviews completeness, tests, and duplication. | Extend later. Add checks for the reuse rule, scope (no drive-by refactors), and the definition of done. Do not put the review procedure in this skill. |
| `wiki-update` | User-facing changelog and how-to pages. | Reference. The domain brief is for agents. The wiki is for people using the app. |
| `code-documentation` | In-code comments for public symbols. | Reference only. No overlap with design docs. |
| `docs-config-authoring` | General Markdown and config writing. | Reference. This skill owns the templates. That skill may type the files. |

## Output Contract

All skills in the **design-doc** phase family use this identical report. Present it in chat before logging progress.

```markdown
### Design Doc Report

**Artifact**
[design doc | domain brief | definition of done checklist | found issue]
[Path to the file.]

**Glossary nouns used**
[List, or "N/A".]

**Diagrams**
- [Title and type for each diagram]

**Reuse check**
[Reused package, or the reason a reimplementation is required, or "N/A".]

**Decision line**
[The options and tradeoffs decision, or "N/A".]

**Found issues logged**
[Issue titles and proposed actions, or "None".]

**Definition of done** (when the work is an implementation)
- Tests: [command and result, or "not yet"]
- `bugs` group: [path, or "no bug fix in this change"]
- Screenshots or recording: [paths, or "N/A"]

**Open questions**
[List or "None".]

**Suggested next step**
[Usually implementation-spec, a test-* skill, or a human review of the decision.]
```

### Design doc checklist

- [ ] The six standards are visible in the template the doc was started from.
- [ ] Glossary is present. Diagram labels and contract names use those nouns.
- [ ] Every section opens with a diagram and has at most three sentences of prose.
- [ ] Diagrams follow the HLD rules (level, limits, ELK, no line through a box).
- [ ] Contracts table is filled.
- [ ] Reuse check names an existing package or states why a reimplementation is required.
- [ ] Options and tradeoffs ends with a decision line.
- [ ] Found issues are logged, with why and a proposed fix. No wholesale refactor was pulled into scope.
- [ ] Writing follows `standards/writing.md`.

## Guardrails

- Do not implement code in this skill. Record the decision, then hand off to `implementation-spec` or an `impl-*` skill.
- Do not invent a second design doc format. If `architecture-planning` is asked for a design document, use this template.
- Do not copy the full HLD checker, test recipes, or wiki procedure into this skill.
- Do not expand the current change to fix an unrelated issue. Log it.
- Do not call work done without the verification in `templates/design-doc/definition-of-done.md`.
- Do not assume a dedicated project bot exists until Nigel chooses the setup for standard 6.
