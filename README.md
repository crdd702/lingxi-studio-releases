# 灵犀创作（LingxiStudio）发布页

Windows x64 便携版 · 作者：**Hakimi Neon × Codex Astra**

AI 通过本机 stdio MCP 写入待审核草稿，生图与生视频在统一界面中人工核对实时报价后确认提交。本仓库仅提供便携版发行包与签名更新清单，不含源码或任何个人数据。

## 最新版本：0.41.0

- **直接下载（GitHub）**：[LingxiStudio_0.41.0_win64.zip](https://github.com/crdd702/lingxi-studio-releases/releases/download/v0.41.0/LingxiStudio_0.41.0_win64.zip)（39.9 MB）
- **发布列表**：[https://github.com/crdd702/lingxi-studio-releases/releases](https://github.com/crdd702/lingxi-studio-releases/releases)
- **更新说明**：正式更名主程序为「灵犀创作.exe」（旧版 0.31.2+ 原地热更新将自动切换并清理旧程序）；豆包工作版及本地 CLI 推送成功后在「环境体检」中自动显示已连通，并拓宽豆包工作版安装目录识别。
- **SHA-256**：`6cecb0f9cf3e87f09a11a69909e5cfb94eef043b16850409c2ae099969d13973`

## 快速上手

1. 将 `LingxiStudio_0.41.0_win64.zip` 完整解压到固定、可写的本地文件夹，保留原目录结构与文件名。
2. 双击运行 `灵犀创作.exe`。
3. 在 Chrome 打开 `chrome://extensions`（或 Edge 打开 `edge://extensions`），开启「开发者模式」，点击「加载已解压的扩展程序」，选择程序旁的 `extension` 目录。
4. 在安装目录运行 `powershell -NoProfile -ExecutionPolicy Bypass -File .\install-mcp.ps1` 配置本地 AI 客户端 MCP（或在命令行执行 `.\lingxi-ai.exe config` 查看配置），重载 AI 客户端后即可使用。

## 在线更新与安全校验

- 支持 Gitee（国内主源）与 GitHub（海外备源）双源检查更新；点击顶栏版本号可手动检查。
- 安装包需同时通过 **SHA-256 完整性校验** 与 **Windows CNG ECDSA P-256 签名验证** 后方可执行原地升级。
- 升级过程保留本地草稿、独立浏览器配置及有效桥接令牌，新版启动异常时自动回滚。
- 升级完成后，如顶部出现扩展版本提醒，请到浏览器扩展页点击一次刷新（↻）并刷新已打开的创作页。

[![Powered by Alma](https://alma.now/badge.svg)](https://alma.now)