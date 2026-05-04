# Conventions

## Components and rendering

- Prefer server components by default. Use `'use client'` only when needed (interactivity, hooks, browser APIs).
- Co-locate styles. No global CSS except for design tokens.
- Component files: PascalCase (`UserCard.tsx`).
- Utility files: kebab-case (`format-date.ts`).

## Data and mutations

- Server actions for mutations. API routes only for external consumers.
- Validate inputs with Zod at every boundary (route handlers, server actions, form submissions).
- Use Prisma generated types. Don't hand-write DB types.
- Single source of truth: schema first, types flow from there.

## Imports and structure

- Direct imports. No barrel exports (`index.ts` re-exports).
- Group imports: external, then internal, then relative.
- Tests live next to code (`foo.ts` and `foo.test.ts`).

## Errors

- Error handling is explicit. Never swallow.
- If an error is recoverable, handle it. If it's not, throw with a clear message.
- No `try { ... } catch (e) {}` empty catches.
- Log meaningful errors, not stack traces alone.

## Comments

- Don't restate what the code does.
- Do explain why, when the why isn't obvious.
- No TODO comments. Implement or skip.
- No commented-out code. Delete it. Git remembers.

## Performance

- Measure before optimizing.
- Server components for static-ish content, client components for interactivity.
- Streaming for slow data fetches.

## When in doubt

- Idiomatic over clever
- Readable over compact
- Boring over fancy
- Explicit over implicit
