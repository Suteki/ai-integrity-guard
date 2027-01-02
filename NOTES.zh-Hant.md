# AI Integrity Guard 0.25.0

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · **繁體中文** · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[使用手冊](https://suteki.github.io/ai-integrity-guard/0.25.0/zh-Hant/)** · [README](README.zh-Hant.md)

AI Integrity Guard 是一款 macOS 應用程式，可追蹤 AI 程式設計代理的操作，並還原不需要的檔案變更。

## 0.25.0 新增功能

- **設定代理程式** · Guard 會在變更前備份現有的設定檔。 更新後，請重新啟動用戶端或重新連接 MCP。
- **暫停監控** → **恢復監控** · 暫停前請先完成受保護的工作。 代理程式會繼續執行，但不進行監控、新快照或檢查。重新啟動後監控仍保持暫停。
- 連接埠 443 常用於 HTTPS。 僅憑位址和連接埠無法確定實際用途。
- 在 **所有群組** 開啟 **僅限啟用**，保留活躍分支及其父節點。將視窗移到目標顯示器，以全螢幕開啟卡片，按 Esc 返回。選取 **最小化為窄條** 後仍會繼續監看。點選收合的群組或選取 **全部還原**。
- 開啟 RTK 或 bash 卡片，查看指令摘要及可取得的測試名稱。刪節號表示隱藏的引數。檢查連線的 PID 與通訊協定。位址和連接埠相符或同時有模型要求，只能作為判斷傳輸原因的線索。分享螢幕前請關閉 **在 Agent Pulse 中顯示任務詳細資訊**。
- 使用書籤設定 A 和 B。在 **對比 → 檔案** 點選檔案事件，即使沒有快照也能跳至該時間點。風險計數和報告會依所選區間調整。比較內容需要快照。篩選不會將回復範圍限制在可見的檔案。
- `guard_set_goal` · 每個步驟都更新同一張卡片。指定 24 個字元的 ID 或群組中唯一的類型，後續使用傳回的 ID。若是 MCP 伺服器本身，請省略 `target`。選填的 `subject` 最多 96 個字元且不超過 240 個 UTF-8 位元組。請勿包含提示詞、機密、路徑或個人資料。標籤會在 5 分鐘後消失。如要提早清除，請傳送不帶主旨的 `clear`。

## 安全性與隱私權檢查

**測試** · 451 項通過 · 5 已略過

**安全性與隱私權** · 8/8 · `guard-privacy-0.25.0.zip`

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

使用開發者 ID DMG 檔案於 Apple Silicon 與 macOS 14 或更新版本。先完成錄製。該應用程式顯示 0.25.0。其下載使用四段式版本 0.25.0.0 以實現自動更新。請使用下載資料夾中的影像與相鄰的校驗和檔進行驗證。

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.0.0-arm64-DeveloperID.dmg.sha256
```

安裝後請檢查可用空間及快照覆蓋範圍。僅靠活動日誌無法還原檔案。
