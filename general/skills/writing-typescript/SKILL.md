---
name: writing-typescript 
description: Best practices when writing *.ts or *.tsx
---

- No `as` casts, `unknown` over `any` for unknown data, `satisfies` over `as`
- Discriminant switch > `in` operator > `typeof`/`instanceof` > user-defined type guard > `as`.
- Must verify the claim. A lying guard is worse than `as` because the bug hides behind a name that says it's safe. Name them `isX` or `hasX`.
- Prefer structured logger diagnostics with enough context to debug from an id. No `console.log` in shipped code.
- Don't mock what you can run. Prefer the framework's real test primitives with leak/disposable checks, and verify UI in a running build. Mock only what you can't run locally.
- Reach for `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof` before declaring a new interface.
- Model variants with a `kind` literal discriminant so impossible states can't be represented. No optional-field bags.
- Keep `T[]` while every operation on it stays total. Strengthen to `NonEmpty<T>` only where the loose type forces `!`, a cast, or a "should never happen" throw.
- Precise structural modeling with minimal ceremony
- Prefer Discriminated Union paired with readonly properties and switch exhaustiveness checking when possible.
- `Promise.all` for independent Promise, prevent waterfall Promises
- On demand `await`, defer `await` until it is needed.
- Setting up tsconfig or eslint config or biome config or even add a custom eslint rule when needed. DO NOT change config to pass the lint or type check
