# TypeScript conventions

## TypeScript Rules

### Type Safety
- Never use `any`. Use `unknown` and narrow.
- Prefer `satisfies` over `as` for type assertions.
- No non-null assertion `!` on user data or API responses.
- Narrow all union cases explicitly — no catch-all `else`.

### Imports
- Path aliases over deep relative paths.
- `import type` for type-only imports.
- Do not barrel-import when one export is needed.

### Error Handling
- `catch (error: unknown)` — never `catch (e: any)`.
- Narrow caught errors before accessing properties.
- No silent error swallowing.
- No throwing plain strings.

### Async
- Await every fallible async call.
- Use `Promise.all` for concurrent operations.
- Add `AbortController` for cancellable fetches.

### Testing
- Co-locate tests with source.
- Mock at the boundary: MSW for HTTP, memfs for filesystem.
- No `as` in tests to bypass type errors.

### Banned
- `@ts-ignore`
- `JSON.parse()` without schema validation
- `process.env.FOO` without undefined check
- Mutating function arguments