# Interaction Test Map

Use this map to pick the smallest useful test surface.

## Pointer and Canvas Gestures

- Element creation by drag: `packages/excalidraw/tests/dragCreate.test.tsx`
- Movement and drag behavior: `packages/excalidraw/tests/move.test.tsx`
- Rotation and transform handles: `packages/excalidraw/tests/rotate.test.tsx`
- Selection boxes and selected elements: `packages/excalidraw/tests/selection.test.tsx`
- Linear element creation/editing: `packages/excalidraw/tests/multiPointCreate.test.tsx`
- Lasso behavior: `packages/excalidraw/tests/lasso.test.tsx`

## Keyboard and Actions

- Shortcut-level behavior: `packages/excalidraw/tests/shortcuts.test.tsx`
- Registered action behavior: `packages/excalidraw/actions/*.test.tsx`
- Action manager dispatch path: `packages/excalidraw/actions/manager.tsx`
- Shortcut labels and mappings: `packages/excalidraw/actions/shortcuts.ts` and `packages/excalidraw/shortcut.ts`

## State and Rendering Signals

- App state restore/default behavior: `packages/excalidraw/tests/appState.test.tsx`
- History effects: `packages/excalidraw/tests/history.test.tsx`
- Render spies used by interaction tests: `packages/excalidraw/renderer/interactiveScene.ts` and `packages/excalidraw/renderer/staticScene.ts`
- Test helpers for scene setup and assertions: `packages/excalidraw/tests/helpers/api.ts`
- Test helpers for pointer and keyboard events: `packages/excalidraw/tests/helpers/ui.ts`

## Practical Rule

Test the narrowest user-visible behavior first. Add lower-level tests only when the bug sits below App-level interaction handling or when a pure helper can be validated without rendering Excalidraw.
