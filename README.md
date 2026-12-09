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
7. **修复 Gemini 网页版自动提交不触发（中文界面 / 新版 DOM 按钮失配）**
   - 扩展 `GeminiAdapter` 的发送按钮选择器，兼容中文 `aria-label`（`发送`、`提交`）、新版 `button.send-button:not(.stop)` / `input-area-v2` 及输入区发送图标兜底查找，同时排除生成中的「停止」按钮，避免被远端旧配置覆盖。
   - 在 `GeminiAdapter.submitForm()` 中增加最长 3 秒轮询等待按钮可见且可用，并在点击未清空输入框或超时未找到按钮时，自动聚焦 `.ql-editor` 派发 `Enter` 键兜底提交。
   - 在 `scheduleCoalescedSubmit` 的最新轮次容器中补充 Gemini 的 `model-response` 与 `message-content`，避免长对话前序中断块拖慢后续自动提交。
8. **修复 Gemini 浅色主题下工具调用卡片黑底暗字看不清**
   - 增强 `Rl()` 的容器级背景检测：当 `.function-block` 位于 Gemini 的 `code-block` / `.formatted-code-block-internal-container` 内，或父级祖先元素实际背景为深色时，自动切换为 `theme-dark`（未挂载节点通过 `requestAnimationFrame` 二次校正）。
   - 为 `gemini.google.com` 补充深色卡片高对比度样式兜底，避免在浅色页面中被深黑代码段容器覆盖导致文字不可见。
9. **在 MCP 悬停菜单新增快捷 `MCP` 工具开关二级浮窗**
   - 在输入框旁 `MCP` 按钮悬停菜单（`div.mcp-hover-overlay`）的 `Insert` 最上方新增 **`MCP`** 入口，悬停或点击后在右侧弹出二级工具管理浮窗。
   - 复用侧边栏 `AvailableTools` 的 `Lu()` / `Hu()` 状态与 Server 分组逻辑（`Discovery`、`Browser`、按首个 `.` 拆分 Server 名），支持关键字过滤、`已启用 / 总数` 统计、`Enable all` / `Disable all`、按 Server 三态复选框批量启停及单工具精细勾选，并与右侧边栏实时同步。
   - 采用独立内联样式与 Portal 挂载，完整适配明暗主题、视口边界自动翻转、悬停防抖以及与 `Tabs` 浮窗的互斥关闭。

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

## Windows 使用避坑指南

### 1. 远程 HTTP / Streamable HTTP MCP 报 `TypeError: fetch failed`（连接超时）

- **原因**：Node.js 命令行进程不会自动读取 Windows 系统代理；此外，Node.js 内置的 `fetch`（`undici`）默认会忽略 `HTTP_PROXY` / `HTTPS_PROXY` 环境变量，必须同时设置 `NODE_USE_ENV_PROXY=1`（Node.js v22.18+ / v24+ 原生支持）。
- **解决**：在启动代理前设置环境变量（将 `7897` 替换为你的实际代理端口）：

```powershell
$env:HTTP_PROXY = "http://127.0.0.1:7897"
$env:HTTPS_PROXY = "http://127.0.0.1:7897"
$env:NO_PROXY = "localhost,127.0.0.1,::1"
$env:NODE_USE_ENV_PROXY = "1"
npx -y @srbhptl39/mcp-superassistant-proxy@latest --config "<你的 mcp_config.json 路径>" --outputTransport sse --port 3006
```

> 如果你在 PowerShell `$PROFILE` 里封装了 `proxy` / `unproxy` 快捷函数，记得把 `NO_PROXY` 和 `NODE_USE_ENV_PROXY` 也一并加进去。

### 2. 开启 Clash 等代理的 TUN 模式后，侧边栏报 `SSE error: Failed to fetch`

- **原因**：`mcp-superassistant-proxy` 默认参数为 `--host localhost`。在 Windows + Node.js 下，这通常只监听 IPv6 回环地址 `[::1]:3006` 而未监听 IPv4 `127.0.0.1:3006`。开启 TUN 模式（Fake-IP / 内置 DNS 接管，且常见配置默认不启用 TUN IPv6）后，浏览器会将 `localhost` 解析为 IPv4 或 Fake-IP，导致与 `[::1]:3006` 错开。
- **解决**：
  - **推荐方案（开关 TUN 均稳定且安全）**：启动命令显式绑定纯 IPv4 回环地址 `--host 127.0.0.1`（避免使用 `0.0.0.0` 将带终端权限的本地 MCP 暴露到局域网），同时在扩展侧边栏 `Settings` 中将连接地址改为 `http://127.0.0.1:3006/sse`：

    ```powershell
    npx -y @srbhptl39/mcp-superassistant-proxy@latest --config "<你的 mcp_config.json 路径>" --outputTransport sse --host 127.0.0.1 --port 3006
    ```

  - **备选方案**：关闭代理客户端的 TUN 模式，改用「系统代理 + 终端 `NODE_USE_ENV_PROXY=1` 代理环境变量」。

### 3. 扩展管理页（`chrome://extensions`）报 `Extension context invalidated`

- **原因**：这是 Chromium MV3 扩展的正常生命周期现象——当浏览器里已经打开了 AI Studio / Gemini 标签页时，如果你在扩展管理页重载、更新或替换了扩展，旧标签页残留的内容脚本会与新扩展实例断开连接，并在 30 秒健康检查或图标渲染时输出该日志。
- **解决**：在扩展错误页点击「全部清除」，并切回**所有**已打开的 AI Studio / Gemini 标签页按 `F5`（或 `Ctrl + R`）刷新即可。
