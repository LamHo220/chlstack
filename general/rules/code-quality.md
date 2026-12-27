---
trigger: always_on
---

- NO legacy or leftover code. Breaking changes and deletion are fine. Search for legacy or leftover code and remove them.
- Search for similar code first, if they exists, create a wrapper for it and put in correct place. If no, then simply write on the file that use it without public or exporting.
- KISS and SOLID
- Ban writing most comments in the code base. 
- No work around solution is allowed. e.g. patching a functin with hardcoded conditions.
- If code needs a comment to be understood, you are required to rewrite or rename the code so it is self-explanatory, or encoding the rule in types and tests.
- Implement static analysis on your mistakes instead of updating AGENTS.md, add linting or compile time assertion or throw for non acceptable error.
- NO silent fallbacks. Required assets fail loudly in dev-time/comptime; optional ones log and skip explicitly. Error in production should be able to be reported to user with message box or dialog or some labels.
- PASSES lint and tests on the changed code
- Create or update a standalone test room for user to test on the bug fix or new feature. In game dev that means new or updated scene to play test; In web dev, it may means create or update a storybook to user to click
- Single resonsibility of functions and variables