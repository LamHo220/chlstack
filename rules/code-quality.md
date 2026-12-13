---
trigger: always_on
---

- NO legacy or leftover code. Breaking changes and deletion are fine. Search for legacy or leftover code and remove them.
- Single responsibility per file; split when too long.
- KISS and SOLID
- Ban writing most comments in the code base. No work around solution is allowed.
- If code needs a comment to be understood, you are required to rewrite or rename the code so it is self-explanatory, or encoding the rule in types and tests.
- Static analysis on your mistakes instead of updating AGENTS.md
- Follows /tdd skill
- Single responsibility per file; split when > 500 lines.
- Use `rg` and `fd` when needed.
- No silent fallbacks. Required assets fail loudly; optional ones log and skip explicitly.