# DeepSeek-chat

DeepSeek Shell 桌面版 —— 基于 Electron 的本地 DeepSeek API 对话客户端。

## 定位

把 DeepSeek 的 API 能力封装成桌面应用：本地管理会话、提示词、附件和密钥，同时提供可切换的官网增强模式。不是简单的网页壳，而是一套带持久化存储、离线 OCR 和流式响应处理的完整客户端。

## 功能

- **流式对话**：支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 三种 SSE 接口格式。
- **会话管理**：多会话、标题搜索、新建/切换、停止生成。
- **附件处理**：拖放导入 PDF 与图片；pdfjs-dist 提取 PDF 文本；tesseract.js 离线 OCR，随包携带中文/英文语言数据。
- **上下文增强**：记忆、技能系统、内置提示词、一键上下文压缩。
- **数据安全**：API Key 使用 Electron safeStorage 加密；存档原子写入并滚动备份；支持导入导出。
- **官网增强模式**：独立持久化 partition 加载 chat.deepseek.com，隔离世界桥接，页面无法接触原生 API；Ctrl+Shift+M 与 API 模式互切。
- **桌面体验**：三栏布局、深浅主题、原生菜单、快捷键、中文界面。

## 下载（Windows x64）

- [NSIS 安装包（Setup）](https://github.com/207739/DeepSeek-chat/releases/download/v1.0.0/DeepSeek.Shell.Setup.1.0.0.exe)
- [ZIP 绿色版](https://github.com/207739/DeepSeek-chat/releases/download/v1.0.0/DeepSeek.Shell.-1.0.0-win.zip)

也可打开 [Releases 页面](https://github.com/207739/DeepSeek-chat/releases/tag/v1.0.0) 查看说明。

## 开发

```bash
npm install
npm start        # 开发运行
npm run dist     # 构建 NSIS 安装包 + ZIP 绿色版
```

> 注意：本环境设置 `ELECTRON_RUN_AS_NODE=1`，启动 Electron 前需 `env -u ELECTRON_RUN_AS_NODE`，否则无法启动图形界面。

## 许可与著作权

本项目全部内容（包括但不限于源代码、文档、配置文件、构建脚本、内置提示词及相关材料）统一采用 **GNU Affero General Public License, Version 3（AGPL-3.0-only）** 授权。完整条款见 [LICENSE](LICENSE)。

该许可依据不因 GitHub 仓库的公开或私有状态而改变；即使仓库暂未公开，仍按 AGPL-3.0-only 执行。

本项目内置提示词（包括 `assets/builtin_prompt_full.txt` 及其合并前的原始提示词文本）的著作权人为 **&#64;Ulysses**（QQ：2011359670）。提示词作为本项目内容的一部分，同样依 AGPL-3.0-only 授权。其他内容的版权归各自作者所有。完整声明见 [NOTICE](NOTICE)。
