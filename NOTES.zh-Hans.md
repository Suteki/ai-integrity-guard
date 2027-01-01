# AI Integrity Guard 0.23.1.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · **简体中文** · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[使用手册](https://suteki.github.io/ai-integrity-guard/0.23.1.1/zh-Hans/)** · [README](README.zh-Hans.md)

AI Integrity Guard 记录编码代理在您的 Mac 上所做的更改。工作开始前先进行快照，查看文件差异，仅撤销您选定的修改。

## 0.23.1.1 新增功能

在全局菜单中选择 15 种语言。本次更新新增了法语、日语、巴西葡萄牙语、简体中文、韩语、意大利语、波兰语、繁体中文、土耳其语、阿拉伯语和荷兰语。阿拉伯语采用从右到左的布局，命令和代码保持原始方向。

## 安全与隐私检查

**Swift 测试** · 315 项通过 · 5 已跳过

**安全与隐私** · 8/8 · `guard-privacy-0.23.1.1.zip`

已签名报告包含 Swift 测试统计数据。检查范围和验证方法见指南。

## 跟随会话

- 连接 Codex、Antigravity、Gemini CLI 或 Claude Code。使用受保护运行执行自定义命令。
- 在 Agent Pulse 中，追踪进程、工具和连接关系。审查被标记的技能和可疑活动。对比报告的令牌使用量和 RTK 估算值。
- 在发起受支持网络调用前进行询问，或阻止目标地址。规则涵盖支持的钩子以及管理的 HTTPS 隧道。本版本没有系统级网络过滤功能。
- 预览一个或多个会话的回滚操作，导出 PDF 或 TXT 报告，或与 Veil 配合使用以监控掩码副本。

## 控制正在运行的任务

- 快照和回滚准备阶段会显示当前步骤及已用时。在恢复开始前，可按取消或按 Esc 键退出。Guard 在开始执行日志提交或文件恢复时即会完成操作。
- 一个受保护的 CLI 或 MCP 启动需要完整的基线以及本地决策，时长不得超过 90 秒。断开连接的调用者将丢失待处理请求。
- 取消 Time Machine 等待会将控制权返回给 Guard。备份可以在 macOS 中继续进行。其他代理保持其记录。

## 试试看

用 [Moonpost](examples/moonpost-guard.zip) 跟踪五项文件更改，只撤销其中两项。指南还介绍了目标地址规则、已标记的技能以及如何与 Veil 交接。

## 语言

界面、警告、报告、指南以及 Moonpost 演示内容均提供 15 种语言支持。您可使用页面顶部的链接切换语言。

## 安装

使用开发者 ID DMG 在 Apple 芯片上配合 macOS 14 或更高版本。请先完成录制。该应用显示版本 0.23.1.1，其下载使用四段式版本 0.23.1.1 实现自动更新。请使用下载文件夹中的相邻校验和文件验证镜像。

```sh
shasum -a 256 -c AI-Integrity-Guard-0.23.1.1-arm64-DeveloperID.dmg.sha256
```

安装后检查可用空间和快照覆盖情况。仅凭活动日志无法恢复文件。
