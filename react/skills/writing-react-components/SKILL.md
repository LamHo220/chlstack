---
name: writing-react-components
description: "Apply these when writing any React components *.tsx"
---

- NO inline components, pass props instead
- Use `? :` instead of `&&` for conditional rendering
- BAN using `useEffect` when not using DOM/Browser APIs, global subscriptions, connecting to WebSocket/chat server, debug only analytics and logging
- Prefer using event handlers or functions
- Derived value can be calculated curing rendering instead of using effect
 
> THE FOLLOWING ONLY APPLIES IF REACT COMPILER NOT ENABLED

- Extract expensive data processing to into memoized components `memo(...)` and data `useMemo(...)`
- Use default constant value for memorized components (e.g. Incorrect: `onClick = () => {}`, Correct: `const NOOP = () => {};` + `onClick = NOOP`)
- Do NOT use `useMemo` and `memo` on simple expressions
- When a hook contains multiple independent tasks with different dependencies, split them into separate hooks.