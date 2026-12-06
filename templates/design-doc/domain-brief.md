# Domain brief

Project: [name]
Path: keep this file in the repo (suggested: `docs/domain-brief.md` or a `CONTEXT.md` section).
Owner of the content: the project's domain expert notes, reviewed by Nigel.

## Standard (Nigel, 6 December 2026)

project level documentation - orchestration each project needs a chief of staff that owns the domain the intent is that when I chat in that project I am talking with the domain expert that this application is serving.

## How to use this file

Load this brief at the start of any chat in this project. A dedicated project bot, if one is later named, loads the same file.

- Anyone working in this repo can act as the domain expert by loading this file.
- A dedicated bot can use this file as its standing brief, without a second copy of the glossary or scope.
- Design docs, issues, and diagrams take their nouns from the glossary below.
- Until Nigel chooses between those two setups, the brief is the source of domain expertise.

## Domain this application serves

[Two or three sentences: the problem, who has it, and what the app does for them.]

## Glossary

The nouns for this problem, kept focused on the domain.

| Noun | Meaning |
|---|---|
| [noun] | [one plain line] |

Design docs, diagram labels, contract names, and issue titles use these words.

## In scope

- [what this project does]

## Out of scope

- [what this project does not do, and where that work lives if it lives elsewhere]

## Packages and services to reuse

| Thing we might build | Reuse from | Notes |
|---|---|---|
| [service or package] | [existing package, repo, or "none yet"] | [when to extract a package] |

If something must be reimplemented, say why here so a design doc can point at it.

## Contracts and systems

| Contract or system | Role | Where it is documented |
|---|---|---|
| [name] | [one line] | [path] |

## Orchestration and handoff

When chatting in this project, stay in this domain. Hand off work that belongs elsewhere.

| Kind of work | Stays here? | Hand off to |
|---|---|---|
| [example: design in this domain] | yes | [this brief, then a design doc] |
| [example: a different project] | no | [the other project's brief] |

## Found issues

If you see a problem while working, log an issue with why it is an issue and what you think should be done.

- If the fix is a wholesale refactor, write a design doc.
- Do not pull that work into the current change.

Issue tracker: [URL or path].

## Setup choice (open)

Standard 6 can be met in two ways, and this brief works for both.

- Each project gets a dedicated bot as its domain expert. That bot loads this brief.
- Each project keeps this brief in the repo, and whoever is working there loads it and acts as that domain's expert.
- Nigel has not picked yet. Do not add a second domain file for a bot.
