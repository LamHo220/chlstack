---
name: verification-test-room
description: Use when implementing any feature, bugfix, refactoring, or behavior change, after writing production code and want user to test.
---

# Test Room

Build a standalone, interactive test room so the user can directly verify every feature, bugfix, or refactor (e.g., playable test scene in game dev, Storybook/playground in web dev, runnable sandbox in CLI/libs).

## Rules

- **Update or create, never leave stale**: Reuse existing harnesses, wrappers, and fixtures; delete obsolete test rooms.
- **Zero hidden setup**: Opens ready to use—no complex instructions, manual preconditions, or hidden state machines.
- **Real system over mocks**: Run real code and state; stub only external boundaries. Never add test-room-only flags or APIs to production code.
- **Stay isolated**: Spotlight the changed behavior so users and reviewers can exercise it immediately.

## Cases to Cover

- **Feature / refactor**: Default path, key variants/controls, and edge states (empty, error, boundary).
- **Bug fix**: A direct repro scenario proving the fix works.

## Verify & Handoff

- Launch and exercise the test room with zero errors, and pass lint and tests on changed code.
- Tell the user how to open it and the exact steps or inputs to verify the change.
