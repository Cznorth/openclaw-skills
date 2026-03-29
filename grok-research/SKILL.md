---
name: grok-research
description: "FALLBACK web search tool (use gemini-research first). Use Grok (via browser automation at grok.com) only when: (1) Gemini is unavailable or blocked; (2) the user explicitly asks to use Grok. Automates grok.com, submits the query, waits for Deep Search to complete, and returns the full structured result."
---

# Grok Research

Use the `browser` tool to automate grok.com and collect deep search results on any topic.

## Workflow

1. Open `https://grok.com` using **`profile=edge`** (the user's logged-in Edge browser)
2. Get the input box ref — **must use `refs="aria"` snapshot**, NOT the default snapshot
   - The input box does NOT appear in default role-based snapshots
   - In the aria snapshot it appears as `paragraph [ref=eXX]` with placeholder text like "你想知道什么？"
3. Click the paragraph ref, then `type` the research prompt into it
4. Press Enter to submit
5. Wait for "停止模型响应" button to disappear — use `act` with `textGone: "停止模型响应"` + `timeoutMs: 120000`
6. If still generating, wait another 120s (repeat as needed — deep search can take 60–120s total)
7. Take a `compact + snapshotFormat=ai` snapshot to extract the full response
8. If a "向下滚动" button is visible, click it and snapshot again to get remaining content
9. Return the complete result to the user

## Input Box Gotchas

- **Never use `selector`** — the browser tool rejects it; always use `ref` from snapshot
- **Never use default snapshot** to find the input — it won't show up
- **Always use `refs="aria"`** snapshot to locate the input paragraph ref
- The input is a `contenteditable` paragraph, not a `<textarea>` — use `type` action with the ref
- If `evaluate` is needed, use single-expression form only (no `const`, no `;` separators)

## Prompt Construction

Craft a clear, specific prompt for Grok. For topic research, use:

```
请帮我搜集关于 [TOPIC] 的信息，包括：[specific aspects the user wants]。请尽量全面，包含官网、GitHub、社区、使用场景等相关信息。
```

Adapt the prompt to match what the user actually wants — don't always use the same template.

## Key Notes

- grok.com may be in Chinese UI — button labels like "停止模型响应" (stop), "向下滚动" (scroll down)
- Grok uses Deep Search by default; it browses multiple sources before answering — this takes 30–90s
- No login required for basic queries, but there are rate limits on unauthenticated sessions
- If a login wall appears, inform the user and stop
- Extract the full text content from the snapshot, not just headings — include all paragraphs, lists, and links
- Present results in a clean, structured format; summarize key points at the top if the response is long
