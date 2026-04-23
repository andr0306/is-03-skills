---
name: change-canvas-interactions
description: Use when changing Excalidraw canvas behavior driven by pointer or keyboard input, including selection, dragging, resizing, element creation, snapping, binding, or render invalidation. Do not use for pure React UI panels, copy-only changes, docs, styles, or data-only export/restore work that does not affect interactive canvas behavior.
---

# Change Canvas Interactions

## Workflow

1. Start from the event path, not the symptom. Check `packages/excalidraw/components/App.tsx`, the relevant action in `packages/excalidraw/actions/`, and any helper in `packages/excalidraw/renderer/`, `packages/excalidraw/scene/`, or `packages/element/src/`.
2. Keep drawing logic in the canvas/rendering pipeline. Do not move shape behavior into React DOM components.
3. Preserve the existing state flow. Use existing App methods, scene mutations, store updates, or `actionManager` paths already used nearby.
4. Treat pointer coordinates, selected element state, and render counts as part of the behavior contract.
5. Add or update a focused test next to the nearest existing behavior test before broadening coverage.

## Test Selection

Read `references/interaction-test-map.md` when choosing where to test a pointer, keyboard, selection, or rendering regression.

Prefer targeted runs while iterating:

```bash
yarn test:app -- --watch=false packages/excalidraw/tests/dragCreate.test.tsx
yarn test:app -- --watch=false packages/excalidraw/tests/selection.test.tsx
yarn test:app -- --watch=false packages/excalidraw/tests/shortcuts.test.tsx
```

Use `Pointer` and `Keyboard` from `packages/excalidraw/tests/helpers/ui.ts` for interaction-heavy tests when possible. Use `fireEvent` directly when the neighboring test already does.

## Guardrails

- Avoid broad refactors in `App.tsx`; isolate the behavior change first.
- Keep tests deterministic with `reseed()` when the neighboring tests already rely on seeded IDs.
- Check both `window.h.elements` and `window.h.state` when the interaction changes state-heavy behavior.
- If the change can alter render scheduling, inspect existing spies on `renderInteractiveScene` and `renderStaticScene` before asserting new counts.
