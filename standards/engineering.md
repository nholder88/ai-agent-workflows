# Engineering standards

These are Nigel's working rules, recorded 6 December 2026. They are tied to Nigel, travel with his work, and do not depend on any one IDE, chat, or agent host. The wording in the list below is Nigel's, with only obvious typos fixed; do not rewrite it.

## The six standards

1. diagrams over essays - if you need to explain a process or flow draw it out, don't try to explain in words
2. use the domain language as much as possible, keep the nouns as focused as possible on the problem we are solving
3. Reuse and refactor - I don't want multiple services that do the same thing, I don't want to repeat a service in multiple projects either if we do something twice it needs to become a package or if not we need to clearly state why it needs to be reimplemented.
4. stay in scope - if you see an issue while working on something log an issue, with the issue why it is an issue and what you think should be done. If the resolution requires a wholesale refactor we need to document it instead of scope creep.
5. if we can't reproduce or verify via tests it's not done. Screenshots of work completed if it's UI related, screen recordings if it's a change to a feature or a process flow. The expectation I have is to be able to run playwright or something similar and see each feature's progression, to run unit tests and see validation of logic and bugs that are fixed. So in a unit test I expect to see a section/group called bugs and have them related to the feature that had an issue
6. project level documentation - orchestration each project needs a chief of staff that owns the domain the intent is that when I chat in that project I am talking with the domain expert that this application is serving.

## Where each standard lives

| # | Standard | Where it is applied |
|---|---|---|
| 1 | Diagrams over essays | `templates/design-doc/design-doc.md`. Each section opens with a Mermaid diagram. |
| 2 | Domain language | Glossary in every design doc. The domain brief owns the noun list. |
| 3 | Reuse and refactor | Reuse check section in the design doc. |
| 4 | Stay in scope | Found-issues section, plus the issue log rule in the design doc skill. |
| 5 | Verified or not done | `templates/design-doc/definition-of-done.md` |
| 6 | Chief of staff / domain owner | `templates/design-doc/domain-brief.md`. Setup choice is still open. |

## Typo fixes in the source list

Only these were changed from the original note:

- "become. A package" to "become a package"
- "why it need to be re implemented" to "why it needs to be reimplemented"
- "each features progression" to "each feature's progression"
- Spacing around the hyphens in items 4 and 6, and the stray space in "5 )"

## Open setup for standard 6

Standard 6 can be met in two ways, and `templates/design-doc/domain-brief.md` works for both. Nigel has not picked yet.

- Each project gets a dedicated bot as its domain expert. That bot loads the domain brief.
- Each project keeps the domain brief in the repo, and whoever is working there loads it and acts as that domain's expert.
