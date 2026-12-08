# MCP SuperAssistant (AI Studio Patched)

基于 [srbhptl39/MCP-SuperAssistant](https://github.com/srbhptl39/MCP-SuperAssistant) `v0.7.3`（MIT License）的本地修复版扩展，重点解决 **Google AI Studio** 长任务自动执行/提交卡顿、禁用发送键死锁、普通 JSON 代码块被误吞，以及无关网页侧边栏注入问题。

## 修复内容

在 `content/index.iife.js` 与 `manifest.json` 中共包含以下修复：

1. **修复工具结果 Chip 导致发送键点不动死锁**
   - 当工具返回结果折叠为 `InputChips` 时，真实 `<textarea>` 为空导致 AI Studio 将发送键置为 `disabled`，浏览器会吞掉 `click` 事件。
   - 在 `InputChips` 增加捕获阶段 `pointerdown` 监听并匹配 `composedPath()`，同时将 `AIStudioAdapter.getChipAnchors()` 的按钮选择器扩展到 `ms-run-button`、`button[aria-label="Run"]`、`button[aria-label*="Send prompt"]`。
2. **修复 AI Studio 自动提交定时器泄漏（点完发送又点停止）**
   - 修复提交等待轮询 `setInterval` 在按钮延后变亮并点击后未清理、每 200ms 继续触发从而误点「Stop」的问题；改用单次完成状态保护并在点击前立即 `clearInterval`。
   - 文本注入改用原生 `HTMLTextAreaElement.prototype` value setter 并派发 `InputEvent` 与 `change` 事件，确保 Angular 正确感知输入变化。
3. **修复 5 秒超时兜底快捷键无效**
   - 超时兜底从普通 `Enter`（在 AI Studio 中仅换行）修正为跨平台发送快捷键：macOS 下发 `Cmd + Enter`（`metaKey`），Windows / Linux 下发 `Ctrl + Enter`（`ctrlKey`）。
4. **修复前序中断导致后续每轮 Auto Submit 干等 60 秒**
   - 将 `scheduleCoalescedSubmit` 对 `.function-block.function-loading` 及 `.function-results-panel[data-call-id]` 的检查限定在最新一轮对话容器（如 `ms-chat-turn`）内，避免长对话前面中断过的块拖慢后续提交。
5. **修复普通 JSON 代码块被误判为卡住的工具调用卡片**
   - 收紧 JSON 工具调用解析器（`AC()`）的判断条件，要求必须出现 `function_call`（或流式半截行明确匹配 `type: "function_ca...`）才接管，避免含 `"type"` 字段的普通格式化 JSON 被替换成永远转圈的 `function` 卡片。
6. **收紧生效站点与移除商店校验元数据**
   - 将 `manifest.json` 的 `content_scripts`、`host_permissions`、`web_accessible_resources` 收敛到仅对 **Google AI Studio**（`*://*.aistudio.google.com/*`）和 **Gemini**（`*://*.gemini.google.com/*`）生效，避免在 X / GitHub 等无关网页出现侧边栏。
   - 移除商店 `_metadata` 目录以及 `manifest.json` 中的 `key`、`update_url`，支持跨平台以「已解压的扩展程序」直接加载。

## 安装使用（macOS / Windows / Linux）

适用于 Chrome / Edge / Brave 等 Chromium 内核浏览器（Windows 可直接复制整个文件夹到固定目录后加载）：

1. 打开浏览器扩展管理页（`chrome://extensions` 或 `edge://extensions`），开启右上角 **开发者模式**。
2. 如果之前安装过商店原版 `MCP SuperAssistant`，先将其 **关闭或移除**，避免同一页面双重注入。
3. 点击 **加载已解压的扩展程序**，选择本仓库根目录文件夹。
4. 在扩展弹窗中按需开启 `Auto Execute`、`Auto Insert`、`Auto Submit`，刷新 AI Studio / Gemini 页面即可使用。

## 配套本地 SSE 代理

```bash
npx -y @srbhptl39/mcp-superassistant-proxy@latest --config "<你的 mcp_config.json 路径>" --outputTransport sse --port 3006
```
