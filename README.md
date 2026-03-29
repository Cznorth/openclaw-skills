# OpenClaw Skills

两个让 OpenClaw AI 代理拥有真正深度搜索能力的 Skills。

## Skills

### 🔍 gemini-research（首选搜索）

用 Gemini（通过浏览器自动化）替代 `web_search`，作为**默认搜索工具**。

- 自动打开 gemini.google.com（已登录账号）
- 支持深度多步骤研究，质量远超普通搜索
- 触发条件：任何信息收集/搜索/研究请求

### 🤖 grok-research（备用搜索）

用 Grok Deep Search（通过浏览器自动化）作为 Gemini 的 fallback。

- 自动打开 grok.com，触发 Deep Search
- 搜索 45+ 来源，思考 30-90s 后给出结构化结果
- 触发条件：Gemini 不可用时，或用户明确要求用 Grok

## 使用方式

两个 skill 都支持 `profile=edge`（接管用户本机 Edge 浏览器的登录态）。

```bash
# 复制到你的 skills 目录
cp -r gemini-research ~/.agents/skills/
cp -r grok-research ~/.agents/skills/
```

## 踩坑记录

- Grok 输入框必须用 `refs="aria"` snapshot 才能找到（默认 snapshot 不显示）
- 输入框是 `contenteditable paragraph`，不是 `textarea`
- 不能用 `selector`，只能用 `ref`
- Gemini 输入框是标准 `textbox`，更稳定

## License

MIT
