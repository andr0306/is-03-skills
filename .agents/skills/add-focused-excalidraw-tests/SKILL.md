---
name: add-focused-excalidraw-tests
description: Use when adding or updating narrowly scoped Vitest and React Testing Library coverage for Excalidraw behavior in packages/excalidraw, including regressions, actions, app state, helpers, fixtures, package exports, or component behavior. Do not use for broad test infrastructure rewrites, browser E2E work, unrelated docs, or production code changes without a test-focused task.
---

# Add Focused Excalidraw Tests

## Workflow

1. Find the nearest existing test file by behavior, not by implementation file name.
2. Reuse local helpers before inventing new setup: `render` from `packages/excalidraw/tests/test-utils.ts`, `API` from `packages/excalidraw/tests/helpers/api.ts`, and `Pointer` or `Keyboard` from `packages/excalidraw/tests/helpers/ui.ts`.
3. Keep the test scenario small enough that a failing assertion points to one behavior.
4. Prefer explicit state or element assertions over broad snapshots. Use snapshots only when the neighboring test already snapshots stable serialized or rendered output.
5. Clean up only what the surrounding file already cleans up. Do not add global resets unless the test introduces shared state.

## Common Test Homes

- App-level behavior: `packages/excalidraw/tests/App.test.tsx` or `packages/excalidraw/tests/excalidraw.test.tsx`
- Actions: colocated `packages/excalidraw/actions/*.test.tsx`
- App state: `packages/excalidraw/tests/appState.test.tsx`
- Pointer behavior: `packages/excalidraw/tests/dragCreate.test.tsx`, `move.test.tsx`, `selection.test.tsx`, or `multiPointCreate.test.tsx`
- Keyboard behavior: `packages/excalidraw/tests/shortcuts.test.tsx`
- Export and restore: `packages/excalidraw/tests/export.test.tsx`, `packages/excalidraw/tests/scene/export.test.ts`, or `packages/excalidraw/tests/data/restore.test.ts`
- Public package behavior: `packages/excalidraw/tests/packages/*.test.tsx`

## Validation

Run the touched test file first:

```bash
yarn test:app -- --watch=false packages/excalidraw/tests/name.test.tsx
```

Then run the closest related suite if the change touches shared helpers, action dispatch, or exported data. Run `yarn test:typecheck` when new test setup changes TypeScript types or shared fixtures.

## Guardrails

- Do not create new test utilities until at least two existing tests would benefit.
- Avoid `any`, `@ts-ignore`, timer hacks, and arbitrary waits.
- Use `waitFor` only around asynchronous UI or scene updates.
- Keep fixture additions small and tied to an assertion in the same change.
