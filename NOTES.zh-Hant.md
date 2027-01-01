# AI Integrity Guard 0.23.1.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · **繁體中文** · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[使用手冊](https://suteki.github.io/ai-integrity-guard/0.23.1.1/zh-Hant/)** · [README](README.zh-Hant.md)

AI Integrity Guard 會記錄您的 Mac 上編碼代理所做的變更。工作開始前先取一個快照，檢視檔案差異，僅取消您選擇的編輯。

## 0.23.1.1 重磅升級！

於全球選單中選擇 15 種語言。本次更新新增法語、日語、巴西葡萄牙語、簡體中文、韓語、義大利語、波蘭語、傳統中文、土耳其語、阿拉伯語及荷蘭語。阿拉伯語使用由右至左的排版，命令與程式碼則維持原始方向。

## 安全性與隱私權檢查

**Swift 測試** · 315 項通過 · 5 已略過

**安全性與隱私權** · 8/8 · `guard-privacy-0.23.1.1.zip`

已簽署的報告包含 Swift 測試統計資料。檢查範圍與驗證方式請參閱指南。

## 追蹤一場會話

- 連接 Codex、Antigravity、Gemini CLI 或 Claude Code。使用 Protected Run 執行自訂指令。
- 在 Agent Pulse 中，追蹤流程、工具與連接關係。檢視標記的技能與可疑活動。比較報告的 token 使用量與 RTK 估計值。
- 在進行支援的網路通訊前請先確認，或阻擋目的地。規則涵蓋支援的 Hook 與 managed HTTPS 通道。此版本無系統網路過濾功能。
- 預覽一個回滾動作，涵蓋一個或多個會話，匯出 PDF 或 TXT 報告，或與 Veil 配對以監控掩碼複製。

## 控制正在執行的任務

- 快照與回滾準備會顯示目前進行的步驟及經過時間。在回復開始前，請按取消或按 ESC。Guard 在啟動後會完成日誌提交或檔案恢復。
- 一個受保護的 CLI 或 MCP 啟動需要完整基線以及當地決策，時間需在 90 秒內完成。若通話者斷線，將會失去待處理請求。
- 中止 Time Machine 的等待會將控制權交還給 Guard。備份可在 macOS 中繼續進行。其他代理會保留其錄製內容。

## 試試看

使用 [Moonpost](examples/moonpost-guard.zip) 追蹤五項檔案變更，僅復原其中兩項。指南也說明了目的地規則、標記的技能和 Veil 交接方式。

## 語言

介面、警告、報告、指南以及 Moonpost 演示皆提供 15 種語言。請使用頁面頂部的連結來切換語言。

## 安裝

使用開發者 ID DMG 檔案於 Apple Silicon 與 macOS 14 或更新版本。先完成錄製。該應用程式顯示 0.23.1.1。其下載使用四段式版本 0.23.1.1 以實現自動更新。請使用下載資料夾中的影像與相鄰的校驗和檔進行驗證。

```sh
shasum -a 256 -c AI-Integrity-Guard-0.23.1.1-arm64-DeveloperID.dmg.sha256
```

安裝後請檢查可用空間及快照覆蓋範圍。僅靠活動日誌無法還原檔案。
