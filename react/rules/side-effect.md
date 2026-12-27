---
trigger: model_decision
description: "Apply these when writing side effect react codes"
---

- BAN using `useEffect` when not using DOM/Browser APIs, global subscriptions, connecting to WebSocket/chat server, debug only analytics and logging
- Prefer using event handlers or functions
- Derived value can be calculated curing rendering instead of using effect