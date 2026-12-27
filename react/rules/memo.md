---
trigger: model_decision
description: "Apply these when writing React.js component that process heavy data in frontend"
---

# ONLY IF REACT COMPILER NOT ENABLED

- Extract expensive data processing to into memoized components `memo(...)` and data `useMemo(...)`
- Use default constant value for memorized components (e.g. Incorrect: `onClick = () => {}`, Correct: `const NOOP = () => {};` + `onClick = NOOP`)
- Do NOT use `useMemo` and `memo` on simple expressions
- When a hook contains multiple independent tasks with different dependencies, split them into separate hooks.