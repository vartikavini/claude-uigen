---
title: Code Editor
category: components
tags: [editor, monaco, code]
sources: [raw/src/components/editor/CodeEditor.tsx]
updated: 2026-06-29
---

# Code Editor

Monaco-based editor for viewing and manually editing VFS files in Code view.

## Responsibilities

- Display content of `selectedFile` from `FileSystemContext`
- Infer language from file extension (js, ts, css, json, md, etc.)
- Write changes back via `updateFile` on every edit

## Behavior

- Empty state when no file is selected
- Dark theme (`vs-dark`), word wrap, no minimap
- Edits trigger `refreshTrigger` → preview updates

## File selection

Managed by `FileSystemProvider`:

- Defaults to `/App.jsx` if present
- Otherwise first root-level file

`FileTree` component sets `selectedFile` on click.

## Related

- [[concepts/virtual-fs]]
- [[components/preview-frame]]
- [[modules/virtual-file-system]]

## Source references

- `raw/src/components/editor/CodeEditor.tsx`
- `raw/src/components/editor/FileTree.tsx`
- `raw/src/lib/contexts/file-system-context.tsx`
