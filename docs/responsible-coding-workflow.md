# Responsible Coding Workflow

This workflow must be followed for every change.

## Core model

- GitHub Issue = the work order
- GitHub Project = the visual board
- Pull Request = the proof/change review
- docs/repo-map.md = the map of where code belongs

## Workflow

For each change:

1. Create a GitHub Issue using the Change Request template.
2. Add it to the Responsible Coding Project board.
3. Fill in "Current code owner" before coding.
4. Check `docs/repo-map.md` before adding or moving code.
5. Move the issue to Building only after the existing implementation has been found.
6. Open a Pull Request.
7. Fill in "What was replaced or removed?" in the PR.
8. Complete the cleanup checklist.
9. Merge only when the PR proves the old code was handled.
10. Move the issue to Done only after the PR is merged and cleanup is verified.

## Key rule

No issue goes to Done unless it says what changed and what was removed.

This rule prevents duplicate implementations, abandoned old code, unclear ownership, and codebase mess.

## Board movement

Use the board columns like this:

- Inbox: New issue, not yet reviewed.
- Scoped: Goal and risk understood.
- Existing Code Found: Current owner/location has been identified.
- Building: Implementation is in progress.
- Cleanup / Replace Old Code: Old paths, duplicate code, temporary files, or obsolete implementations are being removed.
- Testing: Verification is happening.
- Done: PR merged, cleanup complete, and issue clearly states what changed and what was removed.

## Claude/developer instruction

Before making code changes, always answer:

1. What issue is this work linked to?
2. What existing file/function/component owns this behaviour?
3. What files are expected to change?
4. What old code will be removed or replaced?
5. How will the change be verified?

If these cannot be answered, do not start coding yet.
