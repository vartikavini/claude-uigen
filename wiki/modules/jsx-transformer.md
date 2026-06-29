---
title: JSX Transformer
category: modules
tags: [babel, preview, import-map, transpile]
sources: [raw/src/lib/transform/jsx-transformer.ts]
updated: 2026-06-29
---

# JSX Transformer

`raw/src/lib/transform/jsx-transformer.ts` converts virtual `.jsx`/`.tsx` files into runnable browser modules inside a sandboxed iframe preview.

## Responsibilities

- Transpile JSX/TSX with `@babel/standalone` (React automatic runtime)
- Strip CSS imports; collect CSS file content separately
- Build an ES module **import map** with Blob URLs for local files
- Resolve `@/` alias, extensionless paths, and third-party packages via `esm.sh`
- Generate full preview HTML with Tailwind CDN, error UI, and entry bootstrap

## Key functions

| Function | Purpose |
|----------|---------|
| `transformJSX(code, filename, existingFiles)` | Babel transform; returns code, errors, import sets |
| `createBlobURL(code)` | `URL.createObjectURL` for module URLs |
| `createImportMap(files)` | Two-pass: transform all files, then placeholder missing locals |
| `createPreviewHTML(entryPoint, importMap, styles, errors)` | Complete `srcdoc` HTML |

## Import resolution

1. **React** — pinned to `https://esm.sh/react@19` (and jsx-runtime variants)
2. **Local files** — Blob URL per transpiled file; multiple alias keys (`/App.jsx`, `App.jsx`, `@/App.jsx`, extensionless)
3. **npm packages** — `https://esm.sh/{package}`
4. **Missing local imports** — placeholder module exporting empty component

## Error handling

Transform failures per file are collected in `errors[]` and rendered as styled syntax error blocks in the preview HTML instead of loading the app module.

## Entry point convention

Preview expects a default export from `/App.jsx` (or fallbacks — see [[components/preview-frame]]).

## Related

- [[concepts/preview-pipeline]]
- [[components/preview-frame]]

## Source references

- `raw/src/lib/transform/jsx-transformer.ts`
- `raw/src/lib/transform/__tests__/jsx-transformer.test.ts`
