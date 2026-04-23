---
name: validate-export-serialization
description: Use when changing Excalidraw export, import, restore, serialized JSON, embedded PNG/SVG scene metadata, image file references, or tests around .excalidraw and .excalidrawlib data. Do not use for visual-only export dialog UI, unrelated menu copy, or canvas interaction changes unless exported data or restored scene shape can change.
---

# Validate Export Serialization

## Workflow

1. Identify the data boundary first: JSON save/load, embedded image metadata, SVG metadata, library data, or restore normalization.
2. Check the implementation near `packages/excalidraw/data/json.ts`, `packages/excalidraw/data/restore.ts`, `packages/excalidraw/data/blob.ts`, `packages/excalidraw/data/image.ts`, and `packages/excalidraw/scene/export.ts`.
3. Compare behavior against existing tests before adding new fixtures. Prefer updating `packages/excalidraw/tests/export.test.tsx`, `packages/excalidraw/tests/scene/export.test.ts`, or `packages/excalidraw/tests/data/restore.test.ts`.
4. Keep serialized output stable unless the schema or export behavior intentionally changes. Treat snapshot updates as behavior changes that need a clear reason.
5. When a local `.excalidraw` or exported JSON file is involved, inspect the top-level shape before changing code: `type`, `version`, `source`, `elements`, `appState`, and `files`.

## Targeted Validation

Use the smallest command that covers the behavior:

```bash
yarn test:app -- --watch=false packages/excalidraw/tests/export.test.tsx
yarn test:app -- --watch=false packages/excalidraw/tests/scene/export.test.ts
yarn test:app -- --watch=false packages/excalidraw/tests/data/restore.test.ts
```

Run `yarn test:typecheck` when exported types, data shapes, or public utility signatures change.

## Guardrails

- Do not invent schema fields. Check `dev-docs/docs/codebase/json-schema.mdx` and existing data types first.
- Keep file data rules explicit: local JSON can include `files`; database serialization strips files.
- Preserve legacy import coverage for embedded PNG/SVG fixtures unless intentionally removing compatibility.
- Prefer assertions on parsed data over brittle string matching, except where snapshots already define SVG or JSON output.
