---
trigger: glob
globs: "*.zig"
---

- Assert invariants: `std.debug.assert` (runtime) or `@compileError` (comptime).
- No `std.c`
