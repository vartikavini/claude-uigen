---
title: Preview Pipeline
category: concepts
tags: [preview, babel, iframe, esm]
sources: [raw/src/lib/transform/jsx-transformer.ts, raw/src/components/preview/PreviewFrame.tsx]
updated: 2026-06-29
---

# Preview Pipeline

How generated JSX becomes a live React app in the browser without a bundler.

## Pipeline stages

```mermaid
flowchart LR
  A[getAllFiles] --> B[transformJSX per file]
  B --> C[createBlobURL]
  C --> D[build import map]
  D --> E[createPreviewHTML]
  E --> F[iframe srcdoc]
```

## Stage details

1. **Collect files** — `Map<path, content>` from VFS
2. **Transpile** — Babel standalone, React automatic runtime, optional TypeScript preset
3. **Blob URLs** — Each module gets a `blob:` URL in the import map
4. **Resolve imports** — `@/` → root; npm → `esm.sh`; missing → placeholder component
5. **Styles** — `.css` files inlined; Tailwind via CDN script in HTML shell
6. **Bootstrap** — ES module script imports entry default export, mounts with `createRoot`

## Constraints

- No Node.js APIs in generated code
- Third-party packages must be available on `esm.sh`
- CSS imports stripped from JS; content merged into `<style>` tags

## Error surfaces

- **Per-file syntax errors** — Rendered inside iframe before app load
- **Runtime errors** — React error boundary in generated HTML
- **Missing entry** — React empty state in `PreviewFrame`

## Related

- [[modules/jsx-transformer]]
- [[components/preview-frame]]
- [[concepts/virtual-fs]]

## Source references

- `raw/src/lib/transform/jsx-transformer.ts`
- `raw/src/components/preview/PreviewFrame.tsx`
