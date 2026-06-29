---
title: Preview Frame
category: components
tags: [preview, iframe, react]
sources: [raw/src/components/preview/PreviewFrame.tsx]
updated: 2026-06-29
---

# Preview Frame

Live preview panel that re-renders whenever the virtual file system changes.

## Responsibilities

- Subscribe to `refreshTrigger` from `FileSystemContext`
- Resolve entry point (`/App.jsx` preferred)
- Call `createImportMap` + `createPreviewHTML`
- Write result to iframe `srcdoc` with sandbox attributes

## Entry point resolution

Priority order when `/App.jsx` is missing:

1. `/App.jsx`, `/App.tsx`, `/index.jsx`, `/index.tsx`
2. `/src/App.jsx`, `/src/App.tsx`
3. First `.jsx`/`.tsx` file in the VFS

## Sandbox

```html
sandbox="allow-scripts allow-same-origin allow-forms"
```

Both `allow-scripts` and `allow-same-origin` are required for Blob URL import maps.

## Empty states

| Condition | UI |
|-----------|-----|
| No files, first visit | Welcome / "ask AI" prompt |
| No files, after work cleared | "No files to preview" |
| Files but no entry | "Create App.jsx or index.jsx" |

Syntax errors from Babel are shown inside the iframe HTML (not the React error state).

## Related

- [[concepts/preview-pipeline]]
- [[modules/jsx-transformer]]
- [[concepts/virtual-fs]]

## Source references

- `raw/src/components/preview/PreviewFrame.tsx`
- `raw/src/lib/transform/jsx-transformer.ts`
