---
name: code-quality
description: Apply these when writing code, applying fixes, etc
---

- NO legacy or leftover code. Breaking changes and deletion are fine. Search for legacy or leftover code and remove them.
- Search for similar code first, if they exists, create a wrapper for it and put in correct place. If no, then simply write on the file that use it without public or exporting.
- KISS and SOLID
- Ban writing most comments in the code base. 
- No work around solution is allowed. e.g. patching a functin with hardcoded conditions.
- If code needs a comment to be understood, you are required to rewrite or rename the code so it is self-explanatory, or encoding the rule in types and tests.
- Implement static analysis on your mistakes, add linting or compile time assertion or throw for non acceptable error.
- NO silent fallbacks. Required assets fail loudly in dev-time/comptime; optional ones log and skip explicitly. Error in production should be able to be reported to user with message box or dialog or some labels.
- PASSES lint and tests on the changed code
- Create or update a standalone test room for user to test on bug fixs or new features.
- Single resonsibility of functions and variables
- File names and folder should be presensitive by rules or features. E.g. `table.admin.tsx`, `table.user.tsx` or `admin/table.tsx`, `user/table.tsx`
- Load skill `behavior-karpathy-guidelines` for high risk refactor, fixing tricking production bug, large/legacy/team repostories, ambiguous feature requests
- Load skill `behavior-nano-coding` for greenfield scripts, CLI utilities, prototypes, Data pipelines, scrapers, internal glue code, cost-sensitive or long-context coding sessions, autonomous or background agent loops