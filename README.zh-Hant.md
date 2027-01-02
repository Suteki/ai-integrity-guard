# AI Integrity Guard

[![版本 0.25.1](badges/zh-Hant/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![測試 457/457](badges/zh-Hant/total.svg)](#安全性與透明度) [![個別測試 5/5](badges/zh-Hant/separate.svg)](#安全性與透明度) [![安全性與隱私權 8/8](badges/zh-Hant/checks.svg)](#安全性與透明度) [![macOS 已公證](badges/zh-Hant/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![報告 已簽署](badges/zh-Hant/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip)

[開發者檢查與版本記錄](#安全性與透明度)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · **繁體中文** · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[使用手冊](https://suteki.github.io/ai-integrity-guard/0.25.1/zh-Hant/)** · [下載 Mac 版](https://github.com/Suteki/ai-integrity-guard/releases) · [版本說明 · 0.25.1](NOTES.zh-Hant.md)

**AI Integrity Guard** 是一款 macOS 應用程式，可追蹤 AI 程式設計代理的操作，並還原不需要的檔案變更。

Guard 可在代理程序啟動前，對您的專案取一個本地快照。當代理程序運作時，您可看到它所修改的檔案、所執行的工具以及連接的位址。可比對一個或多個會話的差異，並僅恢復您選擇的檔案。

Guard 會獨立運作。搭配 [Veil](https://github.com/Suteki/veil) 來監控您程式碼的掩碼複本。

[GateCheck](https://github.com/Suteki/gatecheck) 以唯讀方式檢查 macOS 安全性設定、DNS 和 Git 儲存庫。

[首次使用](#安裝並檢查覆蓋範圍) · [使用情境](#使用程式設計代理程式) · [試用 Moonpost](#保留路線復原燃料儲備的變更) · [Veil + Guard](#與-veil-連接) · [CLI / MCP](#terminal-與-mcp)

![從 Kiro 與五名工人到兩份選定檔案與一次回滾記錄](media/zh-Hant/moonpost.gif)

*Moonpost，航班 MP-07。實際的 Guard 屏蔽畫面搭配虛構的特工與通訊流量。該示範版本會在磁碟上更動五個檔案，並回滾兩個檔案。CPU、配額與令牌數值僅為範例。*

Moonpost 的所有資料均為虛構，包括工作階段和卡片 ID。

## 安裝並檢查覆蓋範圍

要更換語言，請開啟 **設定**，並在右上角使用地球圖標選項。

1. 開啟已簽署且經公證的 DMG 檔案（適用於 Apple Silicon），並在 macOS 14 或更新版本上執行。將 **AI Integrity Guard** 拖放到「應用程式」資料夾中並啟動。請保留一個正在運行的實例。在更換應用程式之前，請完成所有錄製作業。
2. 在 **設定 → 保護** 中，連接您的客戶端。Codex Desktop 與 CLI、Antigravity、Gemini CLI 與 Claude Code 可傳送 Hook。若出現提示，請確認客戶端的信任，然後啟動新的會話。對於其他工具，請使用 **受保護執行**，並選擇其命令。
3. 開啟 **Health Check** 並在暫存檔上執行 **Recovery Test**。在仰賴回滾前，請檢查專案資料夾、儲存空間備援以及擷取狀態。僅有連接的 hook 並不足以證明快照存在。

[代理程式連線](media/zh-Hant/protection.png) · [工作階段記錄](media/zh-Hant/history.png) · [即時活動](media/zh-Hant/activity.png)

**設定 → 保護 → 代理程式自動保護**

首次安裝時預設勾選此項。請分別連接每個用戶端。取消勾選會暫停自動快照和對這些用戶端所回報位址的檢查。Guard 會在結束進行中的記錄前要求確認。 關閉視窗時選取 **在背景繼續執行** 即可繼續保護。結束 Guard 後，請手動開啟一次以恢復自動啟動。

![安裝並檢查覆蓋範圍](media/zh-Hant/protection.png)

[代理程式自動保護](media/zh-Hant/integrations.png) · [監控](media/zh-Hant/monitoring.png)

## 使用程式設計代理程式

**地圖上看得到 Codex。下一次修改可以復原嗎？** 檢查[代理程式連線](media/zh-Hant/protection.png)，在專案資料夾中開啟新對話。等該資料夾的快照建立完成後再開始。若空間不足，請先暫停工作。事後騰出空間無法還原修改前的檔案。

**我和兩個代理程式修改了同一個專案。** 在[工作階段記錄](media/zh-Hant/history.png)中選取兩次執行。若要保留自己對 `config.json` 的修改，請勿勾選該檔案。在復原預覽中確認只列出產生的檔案。

**新技能要求連線至陌生網域。** 若 Guard 詢問是否允許，請拒絕目前的要求。查看[技能來源及呼叫端](media/zh-Hant/skills.png)，核對網域是否符合預期的服務。單憑共用 IP 位址無法辨識呼叫端。

**夜間的權杖用量突然增加。** 在[統計資料](media/zh-Hant/statistics.png)中選擇日期，比較不同代理程式和模型。若增加的用量主要來自快取輸入，請查看服務供應商的實際帳單。

![活動動態](media/zh-Hant/suspicious.png)

## 安全性與透明度

**0.25.1 · 2027-01-02** · 全部 457 項測試均已通過。首次執行時略過的 5 項測試已個別執行並全數通過。下表列出已簽署報告中的原始結果。

開發者會簽署此安裝程式的測試統計、壓力測試、安全性與隱私權檢查摘要。略過的測試會分開統計。

開發者的檢查僅涵蓋列出的建置版本與情境。檢查未分析加密流量的內容，也無法排除其他流程中傳輸資料的可能性。這些結果不代表獨立認證。

| 版本 | 建置版本 | 測試 · 項通過 | 已略過 | 安全性與隱私權 | 報告 |
|---|---:|---:|---:|---:|---|
| [0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) | 115 | 452 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip) |
| [0.25.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.0.0) | 114 | 451 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.0.0/guard-privacy-0.25.0.zip) |
| [0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1) | 102 | 393 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.24.2.1/guard-privacy-0.24.2.1.zip) |

### 離線模式

開啟 **設定 → 隱私** 以查看 Mac 上有哪些資料會被儲存、應用程式連線時的時間點，以及如何檢視已安裝的版本。啟用 **離線模式** 可暫停更新檢查、下載、遠端完整性驗證及意見回饋。您仍可驗證當地簽署。Guard 也會暫停威脅清單的更新、IP 查詢以及透過其管理隧道的新增連線。

分別在每個應用程式中啟用。它不會隔離其他代理、瀏覽器或系統服務。若要接收更新，請關閉此功能。

![離線模式](media/zh-Hant/privacy.png)

### 確認安裝程式

下載同一版本的 DMG 和 `guard-privacy-0.25.1.zip`。將 ZIP 解壓縮至空白檔案夾，並將 DMG 放入其中。透過另一個可信管道核對公開金鑰指紋。在「終端機」中進入該檔案夾並執行下列指令。如有任何檢查失敗，請停止操作。

```sh
printf '%s  public.pem\n' 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5 | shasum -a 256 -c - &&
openssl dgst -sha256 -verify public.pem -signature SHA256SUMS.sig SHA256SUMS &&
shasum -a 256 -c SHA256SUMS
```

[輔助使用](media/zh-Hant/appearance.png)

## 保留路線，復原燃料儲備的變更

在 Moonpost 演示中，一個代理改善了遞送路線，但也減少燃料儲備，並留下一個偵錯檔案。保留新的路線，並撤銷這兩項不想要的變更。

[下載 Moonpost](examples/moonpost-guard.zip) 並解壓縮至新的資料夾中。您可以在沒有模型帳戶的情況下執行此練習。內含的 README 會說明複製指令。

1. 按下 **⌘N**，選擇僅 `Moonpost/Before`，選擇 **自訂命令**，並輸入下列指令。

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. 選擇 **準備執行**。確認路徑與初始快照，然後選擇 **執行**。開啟 [會話](media/zh-Hant/session.png) 並檢視 [檔案差異](media/zh-Hant/files.png)。共有 48 個地塊與 3 個中轉點，但僅剩 5% 的燃油備用。
3. 選取僅 `flight.json` 與 `debug.trace`。選擇 **預覽回滾… → 安全**。預期會有一項取代與一項刪除。若看到其他路徑，請取消操作。
4. 選擇 **Roll Back · 2**。檢視 [回滾紀錄](media/zh-Hant/result.png)。備援已恢復至 20%。追蹤資料已消失。路徑、地圖與測試仍維持不變。

![安全預覽，含一個取代與一個刪除](media/zh-Hant/rollback.png)

你也可以[在 Agent Pulse 檢查進行中的整批變更](media/zh-Hant/batch.png)。在 **工作階段記錄** 中選取多次執行，檢視合併預覽。安全模式會略過有衝突、記錄缺漏或來源不明的變更。改用其他原則前，請先檢查重疊的編輯。開始多個代理程式共同參與的工作前，請先建立還原點。

[受保護的執行](media/zh-Hant/launch.png)

## 繼續工作

![Kiro, RTK, 一個匿名化工具以及 Agent Pulse 中的五個工作分支](media/zh-Hant/tree.png)

在 **Agent Pulse** 中，開啟節點以查看其父節點、觀察活動、時間以及可用的檔案或網路細節。在回放模式中，Kiro 透過 RTK 和匿名化工具轉交至 Codex、Antigravity、Claude Code，以及兩名本地工作人員 Qwen3 與 Qwen4。下載的練習僅需一個本地指令即可完成。

- 比較 [資源使用情形](media/zh-Hant/resources.png) 由各流程來看。使用時間軸來觀察工作重疊的時間，或使用目的地來分組連接。在設定中隱藏未使用的視圖。
- 在 [Statistics](media/zh-Hant/statistics.png) 中，依照代理與模型過濾日曆。顏色代表領袖，活動強度顯示總體活動量。比較輸入、緩存標記、輸出及報告之配額。RTK 儲存為估算值，僅在有測量資料時提供，若無值則表示 Guard 未取得讀取資料。
- 檢視 [標記活動](media/zh-Hant/suspicious.png) 與 [技能](media/zh-Hant/skills.png)。 任何直接傳遞至解釋器的下載行為均值得調查。 在移除任何技能之前，請檢查來源、檔案及呼叫者。 僅發出警告並不足以證明意圖。

在即時樹狀圖中選取 **所有群組** 或 **依 App 分組**。按 ⌥⌘L，將概覽移到目標螢幕，再選取 **全螢幕觀察**。按 Esc 返回。

在文字比較中啟用 **僅顯示變更** 和 **顯示空白字元**，找出不容易察覺的更改。在 **外觀 → 輔助使用** 選取色覺描述檔，或啟用形狀和圖樣。

在 **所有群組** 開啟 **僅限啟用**，保留活躍分支及其父節點。將視窗移到目標顯示器，以全螢幕開啟卡片，按 Esc 返回。選取 **最小化為窄條** 後仍會繼續監看。點選收合的群組或選取 **全部還原**。

開啟 RTK 或 bash 卡片，查看指令摘要及可取得的測試名稱。刪節號表示隱藏的引數。檢查連線的 PID 與通訊協定。位址和連接埠相符或同時有模型要求，只能作為判斷傳輸原因的線索。分享螢幕前請關閉 **在 Agent Pulse 中顯示任務詳細資訊**。

![指令摘要](media/zh-Hant/command.png)

![網路連線](media/zh-Hant/destination.png)

### 檢查兩個事件之間的更改

**Agent Pulse → 地圖 → 重播**

選取代理程式或專案。將游標拖到檔案發生變動的時刻，切換顯示方式以查看同一時間的網路活動。為事件加入書籤。**遇風險時暫停** 只會暫停重播，記錄仍會繼續。

**對比 → 快照**

按住 Shift 拖移以標記 A 和 B。比較事件，或透過 **報告** 將彙整資料輸出為 PDF 或 TXT。在主視窗中選取記錄完整的工作階段，並預覽回復計畫。快照涵蓋整個工作階段，事件篩選條件不會縮小檔案選取範圍。

使用書籤設定 A 和 B。在 **對比 → 檔案** 點選檔案事件，即使沒有快照也能跳至該時間點。風險計數和報告會依所選區間調整。比較內容需要快照。篩選不會將回復範圍限制在可見的檔案。

![重播](media/zh-Hant/review.gif)

[概覽](media/zh-Hant/replay.png) · [重播 · 對比](media/zh-Hant/interval.png) · [重播 · 檔案](media/zh-Hant/interval-files.png) · [快速鍵與偏好設定](media/zh-Hant/views.png)

## 決定哪些請求可以繼續進行

![一個虛構的子域請求與父域相符](media/zh-Hant/prompt.png)

在 **安全 → 代理防火牆** 中選擇 **智慧保護**。在 **安全 → 風險清單** 中選擇 **詢問**。開啟 [目的地清單](media/zh-Hant/threats.png)，新增 `orbit.example`，並為支援的工具呼叫設定提示策略。在本範例中，`data.orbit.example` 符合該規則。可針對本次會話暫時阻止或允許該呼叫，或透過已儲存的規則處理。當不再需要例外情況時，請移除該例外。

- 使用 **監控** 來觀察連接，使用 **問第一** 來審查未知目的地，或使用 **封鎖** 來限制僅有明確許可的請求。針對欲規則的主機、端口、代理與時間範圍進行範圍設定。使用 **檔案** 來匯入或匯出清單。一個 URL 只貢獻其主機名稱。在套用或啟用自動更新前，請先檢視可選的 HaGeZi 清單。
- 對於相容的保護命令，請啟用 **管理 HTTPS**。客戶端需要已驗證的 CONNECT 代理。[結束連接](media/zh-Hant/connection.png) 會終止 managed 流程。新增封鎖規則以防止新的受保護連接。圖片為模擬流程。
- 請另外檢查[檔案與檔案夾規則](media/zh-Hant/access.png)。執行代理程式前，請先確認[目前的保護模式](media/zh-Hant/firewall.png)。

**此版本未包含系統層級的網路過濾器。** 規則僅適用於用戶端支援的掛鉤及受管理的通道。其他流量仍可能通過。請保留企業安全工具、VPN 和裝置管理設定。

## 與 Veil 連接

Veil → **隱私權檢查 → 專案排除項目 → 使用 .gitignore 規則**

規則也適用於子資料夾和 Git 已追蹤的檔案。取消勾選即可一併檢查這些檔案。

在 Veil 中建立掩蔽複製，啟用 Guard 保護，並於 Agent Pulse 中驗證會話。[檢視交遞流程](media/zh-Hant/handoff.png) 以查看報告之指令、嘗試觸及原始來源以及被拒絕的紀錄。獨立的 Codex 範例記錄了三項指令，其中一項為嘗試觸及來源，另有一項為被拒絕。存取次數取決於客戶端所報告的路徑。檢視 Veil 中恢復的名稱，並另存提案。最終決定在您自己的倉庫中提交何項內容。

![與 Veil 連接](media/zh-Hant/handoff.png)

## Terminal 與 MCP

使用擁有正在運行通道的可執行檔。這些命令會檢查註冊、儲存與恢復。

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

開啟 **設定 → 健康檢查 → 設定 MCP**，選擇用戶端並檢查設定。重新啟動用戶端並呼叫 `guard_status`。若要使用 `guard_preflight`，請啟用 **有批准的保護任務** 並重新啟動用戶端。受保護的啟動需要完整快照，並須在 90 秒內確認。可從報告預覽匯出 PDF 或 TXT。

![健康檢查](media/zh-Hant/health.png)

![GuardApp --help](media/cli.png)

`--workflow` · `guard_set_goal`

每個步驟都更新同一張卡片。指定 24 個字元的 ID 或群組中唯一的類型，後續使用傳回的 ID。若是 MCP 伺服器本身，請省略 `target`。選填的 `subject` 最多 96 個字元且不超過 240 個 UTF-8 位元組。請勿包含提示詞、機密、路徑或個人資料。標籤會在 5 分鐘後消失。如要提早清除，請傳送不帶主旨的 `clear`。

![代理回報的目標](media/zh-Hant/goal.png)

[隔離](media/zh-Hant/isolation.png)

## 保留復原路徑

在 **還原點** 中，長時間任務前保存資料夾的當前工作狀態。在 **設定 → 儲存** 中，檢查保留期限與可用空間，或選擇外部儲存。定期快照必須有 Guard 正在運行。Time Machine 備份是另一種獨立的恢復選項。

使用 **管理資料…** 來導出加密的瀏覽歷史。請將金鑰另行儲存，並在清除任何資料前確認歸檔內容正確。僅導入你信任的歸檔檔。若需報告，請選擇要分享的項目區段，而不是導出完整瀏覽歷史。

![保留復原路徑](media/zh-Hant/storage.png)

[Guard 歷史紀錄](media/zh-Hant/archive.png) · [還原點](media/zh-Hant/point.png)

## 在您依賴回滾之前

- 確認 **快照已準備就緒**，以精確對應專案。空間不足、缺少權限或資料夾不可用，僅能留下活動紀錄。請另存獨立備份。
- 一個資料夾快照可能包含隱藏檔案和憑證。請保護導出的歸檔檔。分享前請先閱讀報告。清除歷史記錄可能會移除復原所需的版本。
- 同一資料夾中其他程序所做的變更可能會出現在相同的差異中。回滾無法召回已上傳的資料、撤銷遠端 API 呼叫，或恢復整個 Mac。
- 一個連接可以傳輸多個請求。加密流量、子過程以及外部工具可能僅部分可見。對於必須與原始環境隔離的工作，請使用獨立的客製化系統。

![在您依賴回滾之前](media/zh-Hant/space.png)
