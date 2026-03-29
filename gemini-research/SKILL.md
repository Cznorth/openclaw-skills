---
name: gemini-research
description: "PRIMARY web search tool. Use Gemini (via browser automation at gemini.google.com) to research any topic. Use INSTEAD OF web_search in all cases: (1) any information-gathering or research request; (2) when the user asks to search, find, collect, or look up anything; (3) web_search returns insufficient/outdated results; (4) the user wants comprehensive, sourced research. Gemini is already logged in and provides deep, structured results with web search. Fallback to grok-research skill only if Gemini is unavailable."
---

# Gemini Research

Use the `browser` tool to automate gemini.google.com for deep web-backed research. Gemini is logged in (Google account) — no auth needed.

## Workflow

1. Open `https://gemini.google.com` using **`profile=edge`** (the user's logged-in Edge browser)
2. Take a `refs="aria"` snapshot to find the input box
   - Input appears as `textbox "为 Gemini 输入提示" [ref=eXX]` — use this ref directly
3. Click the textbox ref, then `type` the research prompt
4. Press Enter to submit
5. Wait for "停止回答" button to disappear — use `act` with `textGone: "停止回答"` + `timeoutMs: 120000`
   - Gemini deep research takes 60–300s; repeat wait if still generating
6. Take a `compact + snapshotFormat=ai` snapshot to extract the full response
7. Return the complete structured result to the user

## Input Box Notes

- Input is a standard `textbox` — appears reliably in `refs="aria"` snapshot
- Use `type` action with the ref (not `fill`, not `selector`)
- If the page redirects to `/app` after clicking, that's normal — re-snapshot to get updated refs

## Prompt Construction

Write a clear, specific Chinese prompt for best results:

```
请帮我深度搜集关于 [TOPIC] 的信息，包括：[specific aspects]。请尽量全面，搜索最新信息。
```

Adapt to the user's actual request — include specific angles they care about.

## Key Notes

- Gemini UI is in Chinese: "停止回答" = stop generating, "Gemini 说" = response section
- Gemini does multi-step deep research (shows status like "Analyzing...", "Exploring...") before answering
- Response appears under `heading "Gemini 说"` in the snapshot
- If Gemini is blocked or shows login wall → fall back to `grok-research` skill
- Extract full content including all paragraphs, lists, code blocks, and links
- Present results in clean structured format; summarize key points at top if response is long
