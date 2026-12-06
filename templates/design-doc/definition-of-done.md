# Definition of done

This checklist applies Nigel's fifth standard. Work is not done if it cannot be reproduced or verified by tests.

## Standard (Nigel, 6 December 2026)

if we can't reproduce or verify via tests it's not done. Screenshots of work completed if it's UI related, screen recordings if it's a change to a feature or a process flow. The expectation I have is to be able to run playwright or something similar and see each feature's progression, to run unit tests and see validation of logic and bugs that are fixed. So in a unit test I expect to see a section/group called bugs and have them related to the feature that had an issue

## Gate

A change is done only when every row that applies has a path or a command result. "Looks right on my machine" is not enough.

| Check | When it applies | Evidence |
|---|---|---|
| Unit or integration tests pass | Any logic change | Test command and result |
| `bugs` group in the unit tests | A bug was fixed | Group named `bugs`, named after or tagged with the feature that had the issue |
| Playwright (or similar) run for the feature | A user-facing feature or flow | Command and result that show the feature's progression |
| Screenshots of the completed work | UI work | File paths |
| Screen recording | A change to a feature or a process flow | File path |

## Unit tests and the `bugs` group

- Happy path, error path, and edge cases stay in the usual groups.
- When a bug is fixed, add or update a group named `bugs`. Tie that group to the feature that had the issue, in the group title or in a tag.
- Prefer one regression test per fixed bug, named after the issue or the failure.
- Test layout stays in `test-backend-unit` and `test-frontend-unit`. This file only requires the `bugs` group.

Example shape (adapt to the project's runner):

```ts
describe('AnswerGrillQuestion', () => {
  describe('bugs', () => {
    it('rejects a second answer with already_answered (issue #N)', () => {
      // ...
    });
  });
});
```

```python
class TestAnswerGrillQuestion:
    class TestBugs:
        def test_second_answer_is_already_answered(self):
            ...
```

## Playwright and visual evidence

- Use Playwright, or the project's equivalent, so Nigel can run one command and see each feature's progression.
- UI work: store screenshots of the completed states (loaded, empty, error, as they apply).
- A change to a feature or a process flow: store a screen recording of the path, next to the test evidence or in the doc folder named in the project brief.
- Keep feature progression tests and screenshot comparison in `test-e2e-ui`. This file adds the recording requirement for process flow changes.

## What this file does not cover

- Design decisions. Those belong in the design doc.
- Code review scoring.
- User-facing changelog text.
