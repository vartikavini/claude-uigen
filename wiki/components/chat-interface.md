---
title: Chat Interface
category: components
tags: [ui, chat, react]
sources: [raw/src/components/chat/ChatInterface.tsx]
updated: 2026-06-29
---

# Chat Interface

Primary chat UI in the left panel. Thin presentation layer over `ChatContext`.

## Responsibilities

- Render message list and input form
- Auto-scroll to bottom on new messages
- Reflect streaming/loading state from `useChat` status

## Structure

```
ChatInterface
├── ScrollArea → MessageList
└── MessageInput
```

## Data source

All state comes from [[modules/chat-api]] client side via `useChat()`:

- `messages`, `input`, `handleInputChange`, `handleSubmit`
- `status === "streaming"` drives loading indicators

## Related components

- `MessageList` — renders messages, markdown via `MarkdownRenderer`
- `MessageInput` — textarea + submit; disabled while loading

## Related

- [[flows/component-generation]]
- [[architecture/data-flow]]

## Source references

- `raw/src/components/chat/ChatInterface.tsx`
- `raw/src/components/chat/MessageList.tsx`
- `raw/src/components/chat/MessageInput.tsx`
- `raw/src/lib/contexts/chat-context.tsx`
- `raw/src/components/chat/__tests__/ChatInterface.test.tsx`
