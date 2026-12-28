# Engineering rules (factory baseline)

> This is a starting point, not gospel. Change it to match how your team actually works.
> A guardrail only takes effect after it has been reviewed and approved (active).

## Code

- Do not use `any` in production code.
- Do not commit debug `console.log` calls.
- Do not hardcode secrets; read them from environment variables.
- Public functions must have JSDoc describing parameters and return value.
- Prefer `const`; avoid `let`.

## Change process

- Adding a third-party dependency requires the reason and the alternatives considered in the change description.
- Changing the database schema requires a matching migration script.

## Terminology

- Loomoya is a runtime that compiles engineering methodology into runnable assets.

## Verify before commit

```bash
pnpm typecheck
pnpm test
```
