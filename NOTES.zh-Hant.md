# AI Integrity Guard 0.24.2.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · **繁體中文** · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[使用手冊](https://suteki.github.io/ai-integrity-guard/0.24.2.1/zh-Hant/)** · [README](README.zh-Hant.md)

AI Integrity Guard 是一款 macOS 應用程式，可追蹤 AI 程式設計代理的操作，並還原不需要的檔案變更。

## 0.24.2.1 新增功能

- 重播已記錄的時段，為含有警告的事件加入書籤，並比較可用的檔案版本。新增的報告可彙整該時段的資料。
- 在同一個畫面上查看多個代理程式，依 App 將程序分組，或將概覽移到第二部顯示器。新增配色、圖樣和對比選項，方便辨識圖上的資訊。
- 再次開啟 Guard 時會回到原本的視窗。現在可以取消重新整理記錄，也可以在結束前查看進行中的記錄。重新連接 Codex 時會保留自動保護設定。

## 安全性與隱私權檢查

**測試** · 393 項通過 · 5 已略過

**安全性與隱私權** · 8/8 · `guard-privacy-0.24.2.1.zip`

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

使用開發者 ID DMG 檔案於 Apple Silicon 與 macOS 14 或更新版本。先完成錄製。該應用程式顯示 0.24.2.1。其下載使用四段式版本 0.24.2.1 以實現自動更新。請使用下載資料夾中的影像與相鄰的校驗和檔進行驗證。

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

安裝後請檢查可用空間及快照覆蓋範圍。僅靠活動日誌無法還原檔案。
