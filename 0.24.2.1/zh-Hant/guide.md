# AI Integrity Guard · 0.24.2.1

[使用手冊](https://suteki.github.io/ai-integrity-guard/0.24.2.1/zh-Hant/) · [下載 Mac 版](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)


### 快速入門

- [概覽](#overview)
- [安裝並檢查覆蓋範圍](#install)
- [使用程式設計代理程式](#cases)
- [在您依賴回滾之前](#limits)

### 範例專案

- [保留路線，復原燃料儲備的變更](#moonpost)

### 操作指南

- [代理程式自動保護](#g-connect)
- [受保護的執行](#g-run)
- [活動動態](#g-activity)
- [繼續工作](#pulse)
- [重播](#replay)
- [工作階段記錄](#g-history)
- [還原點](#g-points)
- [Guard 歷史紀錄](#g-storage)
- [代理程式防火牆](#g-rules)
- [決定哪些請求可以繼續進行](#firewall)
- [技能](#g-skills)
- [統計資料](#g-reports)
- [隔離](#g-isolation)
- [健康檢查](#g-recovery)
- [與 Veil 連接](#connected)
- [保留復原路徑](#recovery)

### 參考資料

- [快速鍵與偏好設定](#shortcuts)
- [輔助使用](#accessibility)
- [Terminal 與 MCP](#terminal)
- [CLI 參考](#cli-reference)
- [MCP 工具](#mcp-tools)
- [離線模式](#offline)
- [控制正在執行的任務](#cancel)
- [版本說明](#release)

<a id="overview"></a>

## 概覽

**AI Integrity Guard** 是一款 macOS 應用程式，可追蹤 AI 程式設計代理的操作，並還原不需要的檔案變更。

Guard 可在代理程序啟動前，對您的專案取一個本地快照。當代理程序運作時，您可看到它所修改的檔案、所執行的工具以及連接的位址。可比對一個或多個會話的差異，並僅恢復您選擇的檔案。

Guard 會獨立運作。搭配 [Veil](https://suteki.github.io/veil/0.24.2.1/zh-Hant/) 來監控您程式碼的掩碼複本。

[GateCheck](https://github.com/Suteki/gatecheck) 以唯讀方式檢查 macOS 安全性設定、DNS 和 Git 儲存庫。

![從 Kiro 與五名工人到兩份選定檔案與一次回滾記錄](../media/zh-Hant/moonpost.gif)

*Moonpost，航班 MP-07。實際的 Guard 屏蔽畫面搭配虛構的特工與通訊流量。該示範版本會在磁碟上更動五個檔案，並回滾兩個檔案。CPU、配額與令牌數值僅為範例。*

<a id="install"></a>

## 安裝並檢查覆蓋範圍

[下載 Mac 版 · 0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

再次開啟 App 會返回同一 macOS 帳號的使用中視窗。CLI 和 MCP 可同時執行。

要更換語言，請開啟 **設定**，並在右上角使用地球圖標選項。

![設定](../media/zh-Hant/appearance.png)

1. 開啟已簽署且經公證的 DMG 檔案（適用於 Apple Silicon），並在 macOS 14 或更新版本上執行。將 **AI Integrity Guard** 拖放到「應用程式」資料夾中並啟動。請保留一個正在運行的實例。在更換應用程式之前，請完成所有錄製作業。

   ![1 · AI Integrity Guard](../media/zh-Hant/welcome.png)

2. 在 **設定 → 保護** 中，連接您的客戶端。Codex Desktop 與 CLI、Antigravity、Gemini CLI 與 Claude Code 可傳送 Hook。若出現提示，請確認客戶端的信任，然後啟動新的會話。對於其他工具，請使用 **受保護執行**，並選擇其命令。

   ![2 · 代理程式自動保護](../media/zh-Hant/protection.png)

3. 開啟 **Health Check** 並在暫存檔上執行 **Recovery Test**。在仰賴回滾前，請檢查專案資料夾、儲存空間備援以及擷取狀態。僅有連接的 hook 並不足以證明快照存在。

   ![3 · 健康檢查](../media/zh-Hant/health.png)

[代理程式連線](../media/zh-Hant/protection.png) · [工作階段記錄](../media/zh-Hant/history.png) · [即時活動](../media/zh-Hant/activity.png)

<a id="cases"></a>

## 使用程式設計代理程式

**地圖上看得到 Codex。下一次修改可以復原嗎？** 檢查[代理程式連線](../media/zh-Hant/protection.png)，在專案資料夾中開啟新對話。等該資料夾的快照建立完成後再開始。若空間不足，請先暫停工作。事後騰出空間無法還原修改前的檔案。

![代理程式自動保護](../media/zh-Hant/protection.png)

**我和兩個代理程式修改了同一個專案。** 在[工作階段記錄](../media/zh-Hant/history.png)中選取兩次執行。若要保留自己對 `config.json` 的修改，請勿勾選該檔案。在復原預覽中確認只列出產生的檔案。

![工作階段記錄](../media/zh-Hant/history.png)

**新技能要求連線至陌生網域。** 若 Guard 詢問是否允許，請拒絕目前的要求。查看[技能來源及呼叫端](../media/zh-Hant/skills.png)，核對網域是否符合預期的服務。單憑共用 IP 位址無法辨識呼叫端。

![技能](../media/zh-Hant/skills.png)

**夜間的權杖用量突然增加。** 在[統計資料](../media/zh-Hant/statistics.png)中選擇日期，比較不同代理程式和模型。若增加的用量主要來自快取輸入，請查看服務供應商的實際帳單。

![統計資料](../media/zh-Hant/statistics.png)

<a id="limits"></a>

## 在您依賴回滾之前

- 確認 **快照已準備就緒**，以精確對應專案。空間不足、缺少權限或資料夾不可用，僅能留下活動紀錄。請另存獨立備份。
- 一個資料夾快照可能包含隱藏檔案和憑證。請保護導出的歸檔檔。分享前請先閱讀報告。清除歷史記錄可能會移除復原所需的版本。
- 同一資料夾中其他程序所做的變更可能會出現在相同的差異中。回滾無法召回已上傳的資料、撤銷遠端 API 呼叫，或恢復整個 Mac。
- 一個連接可以傳輸多個請求。加密流量、子過程以及外部工具可能僅部分可見。對於必須與原始環境隔離的工作，請使用獨立的客製化系統。

![僅記錄記錄 · 無快照](../media/zh-Hant/space.png)

<a id="moonpost"></a>

## 保留路線，復原燃料儲備的變更

在 Moonpost 演示中，一個代理改善了遞送路線，但也減少燃料儲備，並留下一個偵錯檔案。保留新的路線，並撤銷這兩項不想要的變更。

[下載 Moonpost](../examples/moonpost-guard.zip) 並解壓縮至新的資料夾中。您可以在沒有模型帳戶的情況下執行此練習。內含的 README 會說明複製指令。

1. 按下 **⌘N**，選擇僅 `Moonpost/Before`，選擇 **自訂命令**，並輸入下列指令。

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

![1 · 受保護的執行](../media/zh-Hant/launch.png)

2. 選擇 **準備執行**。確認路徑與初始快照，然後選擇 **執行**。開啟 [會話](../media/zh-Hant/session.png) 並檢視 [檔案差異](../media/zh-Hant/files.png)。共有 48 個地塊與 3 個中轉點，但僅剩 5% 的燃油備用。

   ![2 · 工作階段記錄 · Moonpost](../media/zh-Hant/session.png) ![2 · 檔案 → 之前 / 之後 / 差異](../media/zh-Hant/files.png)

3. 選取僅 `flight.json` 與 `debug.trace`。選擇 **預覽回滾… → 安全**。預期會有一項取代與一項刪除。若看到其他路徑，請取消操作。

   ![3 · 安全預覽，含一個取代與一個刪除](../media/zh-Hant/rollback.png)

4. 選擇 **Roll Back · 2**。檢視 [回滾紀錄](../media/zh-Hant/result.png)。備援已恢復至 20%。追蹤資料已消失。路徑、地圖與測試仍維持不變。

   ![4 · 工作階段記錄 · Moonpost](../media/zh-Hant/result.png)

你也可以[在 Agent Pulse 檢查進行中的整批變更](../media/zh-Hant/batch.png)。在 **工作階段記錄** 中選取多次執行，檢視合併預覽。安全模式會略過有衝突、記錄缺漏或來源不明的變更。改用其他原則前，請先檢查重疊的編輯。開始多個代理程式共同參與的工作前，請先建立還原點。

![選擇會話 → 查看變更 → 預覽還原內容](../media/zh-Hant/batch.png)

<a id="g-connect"></a>

## 代理程式自動保護

**設定 → 保護 → 代理程式自動保護** · 已連接的代理程式預設啟用此選項。取消勾選會暫停自動記錄和位址檢查。重新連接後仍保留設定。

![設定 → 保護 → 代理程式自動保護](../media/zh-Hant/paused.png)

先在暫時的專案中測試整合。請代理程式只建立一個 `check.txt` 檔案，再到 Guard 開啟對應的記錄。

1. **設定 → 保護 → 代理程式自動保護 → 連線** (⌘,). 連接所需的用戶端，再開始新的工作階段。

2. **檢查頻道**。此測試只會驗證連線，不會建立快照。

   ![1–2 · 代理程式自動保護](../media/zh-Hant/protection.png)

3. 交付實際專案前，請確認以下狀態。**快照已就緒**.

   ![3 · 快照已就緒](../media/zh-Hant/session.png)

### 客戶端

- **Codex Desktop / CLI** · 在 Hooks 中核准 Guard 指令。記錄從送出要求開始，直到用戶端回報完成為止。
- **Antigravity** · 多次模型呼叫可能屬於同一筆記錄。請等候主要要求完成。
- **Gemini CLI** · 檢查代理程式回合的開始與結束事件，或工作階段結束事件。
- **Claude Code** · 檢查要求，以及停止、失敗或工作階段結束事件。

**僅記錄記錄 · 無快照**。檢查保留空間或改用較小的檔案夾。單靠日誌無法還原檔案。

![僅記錄記錄 · 無快照](../media/zh-Hant/space.png)

**中斷連線**。等目前的任務結束後再中斷用戶端連線。

<a id="g-run"></a>

## 受保護的執行

選取儲存庫以外的空白檔案夾，執行一次 `touch check.txt`。應該只會出現一個新檔案。

1. **⌘N → 選擇資料夾 → 自訂命令**。使用不含密碼和密鑰的非互動式指令。

   ![1 · 受保護的執行](../media/zh-Hant/launch.png)

2. **保護另一個資料夾**。檢查隱藏檔案和其他檔案夾。

   ![2 · 保護另一個資料夾](../media/zh-Hant/folders.png)

3. **準備執行 → 執行** → 檔案 → 差異

   ![3 · 檔案 → 之前 / 之後 / 差異](../media/zh-Hant/files.png)

**設定 → 整合 → 新增自訂代理**。選取代理程式的執行檔。選取 Node.js 等共用直譯器時，也可能納入無關的程序。

**Cursor / GitHub Copilot** · **整合 → 複製事件設定**。檢查設定片段，將所需項目整合至用戶端設定。僅複製不會變更設定。單靠事件也不會產生快照。

![設定 → 整合 → 新增自訂代理](../media/zh-Hant/integrations.png)

**設定 → 監控 → 檢測背景中的代理程式**。資料夾事件無法判斷誰修改了檔案。變更前請先建立還原點。

![設定 → 監控 → 檢測背景中的代理程式](../media/zh-Hant/monitoring.png)

<a id="g-activity"></a>

## 活動動態

如果一個程序讀取檔案的同時，另一個程序正在傳送資料，請先確認各程序由誰啟動，再判斷兩者是否有關。

1. **⇧⌘L → Agent Pulse → 樹**。依 PID 搜尋並開啟子節點。檢查父程序和已執行的時間。

   ![1 · Agent Pulse](../media/zh-Hant/tree.png)

2. **資源**。代理總數包含子流程。條形圖為各欄位最大值的相對值。

   ![2 · 資源](../media/zh-Hant/resources.png)

3. **傳送目的地**。按鍵顯示通訊流向。共享地址不會建立代理之間的通訊。

   ![3 · 傳送目的地](../media/zh-Hant/destinations.png)

4. **⇧⌘A → 活動動態 → 15 分鐘 → 暫停**。只暫停顯示，記錄仍會繼續。

5. **僅顯示標記項目** · 路徑、代理或位址

   ![4–5 · 活動動態](../media/zh-Hant/activity.png)

**網路 → 本次執行的診斷** · 已接收 / 已傳送 / 連接狀態 / 整合請求

![網路 → 本次執行的診斷](../media/zh-Hant/session.png)

<a id="pulse"></a>

## 繼續工作

![Agent Pulse](../media/zh-Hant/tree.png)

在 **Agent Pulse** 中，開啟節點以查看其父節點、觀察活動、時間以及可用的檔案或網路細節。在回放模式中，Kiro 透過 RTK 和匿名化工具轉交至 Codex、Antigravity、Claude Code，以及兩名本地工作人員 Qwen3 與 Qwen4。下載的練習僅需一個本地指令即可完成。

![Agent Pulse · PID](../media/zh-Hant/processes.png) ![Agent Pulse · 繼續工作](../media/zh-Hant/board.png)


- 比較 [資源使用情形](../media/zh-Hant/resources.png) 由各流程來看。使用時間軸來觀察工作重疊的時間，或使用目的地來分組連接。在設定中隱藏未使用的視圖。

![資源](../media/zh-Hant/resources.png) ![Agent Pulse · 活動動態](../media/zh-Hant/timeline.png) ![傳送目的地](../media/zh-Hant/destinations.png) ![快速鍵與偏好設定](../media/zh-Hant/views.png)

- 在 [Statistics](../media/zh-Hant/statistics.png) 中，依照代理與模型過濾日曆。顏色代表領袖，活動強度顯示總體活動量。比較輸入、緩存標記、輸出及報告之配額。RTK 儲存為估算值，僅在有測量資料時提供，若無值則表示 Guard 未取得讀取資料。

![統計資料](../media/zh-Hant/statistics.png)

- 檢視 [標記活動](../media/zh-Hant/suspicious.png) 與 [技能](../media/zh-Hant/skills.png)。 任何直接傳遞至解釋器的下載行為均值得調查。 在移除任何技能之前，請檢查來源、檔案及呼叫者。 僅發出警告並不足以證明意圖。

![安全性 → 活動](../media/zh-Hant/suspicious.png) ![技能](../media/zh-Hant/skills.png)

<a id="replay"></a>

## 重播

**所有群組 → 依 App 分組** · 比較所有群組或依 App 合併程序。兩個 PID 可能屬於同一對話。

![Agent Pulse · 繼續工作](../media/zh-Hant/board.png)

**⌥⌘L** · **全螢幕觀察** · 先將視窗移至所需的顯示器。按 Esc 返回。

### Agent Pulse → 地圖 → 重播

選取代理程式、專案和通道。按一下時間軸，或在時間軸取得焦點後按 ← 和 →。空白鍵可切換播放與暫停。切換檢視會保留目前位置。

![重播](../media/zh-Hant/replay.png)

**遇風險時暫停** · 在標記的事件處暫停播放。記錄仍會繼續。

**加入書籤 → 書籤** · 儲存目前事件，再從旁邊的選單返回該事件。清除瀏覽記錄時也會移除書籤。

![重播](../media/zh-Hant/clock.png)

### 所選區間

**對比 → 事件** · 設定 A 和 B，或按住 Shift 拖移。事件過濾條件會縮小列表範圍。比較區間內最早和最晚的可用快照。差異無法證明誰在何時編輯了檔案。

**對比 → 快照 → 預覽還原內容** · 在主視窗選取有兩份快照的完整工作階段。事件過濾條件不會限制檔案列表。確認前請核對路徑並取消勾選要保留的更動。Guard 會略過衝突。

![對比 → 事件](../media/zh-Hant/interval.png)

**報告** · 將選定區間或可見時間範圍輸出為 PDF 或 TXT。

![統計資料 · PDF](../media/zh-Hant/summary.png)

<a id="g-history"></a>

## 工作階段記錄

如果兩個代理程式都修改了 `route.json`，請暫停兩者，將自己的修改另存至其他位置。

1. **⌘2 → ⌘F** · 專案、檔案、代理或 PID. 未有快照的會話記錄在記錄中。無法確認檔案內容未變。

   ![1 · 工作階段記錄](../media/zh-Hant/history.png)

2. **切換地圖** → `route.json`

   ![2 · 切換地圖](../media/zh-Hant/session.png)

3. **檔案 → 之前 / 之後 / 差異**。檢查後續編輯中是否有想保留的修改。

   ![3 · 檔案 → 之前 / 之後 / 差異](../media/zh-Hant/files.png)

4. **選擇會話 → 查看變更 → 預覽還原內容** (⇧⌘R). 選取兩次執行。清除篩選條件，核對所有選取的路徑，包括將刪除的檔案，再進行確認。

   ![4 · 選擇會話 → 查看變更 → 預覽還原內容](../media/zh-Hant/batch.png)

### 預覽還原內容

- **安全**。略過衝突、記錄缺漏或來源不明的更改。
- **合併編輯**。保留相容的文字編輯。略過未解決衝突的檔案。
- **完整還原**。將每個專案選取的路徑還原至所選最早工作階段的初始狀態。這可能會覆寫較新的修改。

![工作階段記錄](../media/zh-Hant/rollback.png)

**取消還原**。若要復原回復操作，請開啟新產生的記錄，檢閱反向操作計畫並確認。涉及多個專案時，請逐筆檢閱記錄。

![工作階段記錄 · Moonpost](../media/zh-Hant/result.png)

<a id="g-points"></a>

## 還原點

移轉前儲存初始狀態，在名稱中加入日期。

1. **⇧⌘S → 還原點名稱 → 儲存還原點**。等所有寫入作業結束。檢查檔案夾和略過的項目。

   ![1 · 還原點](../media/zh-Hant/point.png)

2. **還原點 → 與 Mac 比對**。移轉後比較差異，只選取想還原的路徑。

   ![2 · 檔案 → 之前 / 之後 / 差異](../media/zh-Hant/files.png)

3. **設定 → 儲存空間 → 在 Guard 執行中安排 → 選擇目錄以安排**。設定間隔並讓 Guard 持續執行。

   ![3 · 設定 → 儲存空間 → 管理資料](../media/zh-Hant/storage.png)

4. **選擇外部儲存**。使用容量至少與內建磁碟相同且受支援的磁碟機。讀取版本時請保持連接。

   ![4 · 選擇外部儲存](../media/zh-Hant/drives.png)

**開始 Time Machine 備份**。先在系統設定中設定 Time Machine 資料片。Guard 的還原點獨立運作。

<a id="g-storage"></a>

## Guard 歷史紀錄

更換 Mac 前，請結束進行中的記錄，並連接所有存有版本的磁碟機。

1. **設定 → 儲存空間 → 管理資料** · Guard 歷史紀錄

   ![1 · 設定 → 儲存空間 → 管理資料](../media/zh-Hant/storage.png) ![1 · Guard 歷史紀錄](../media/zh-Hant/archive.png)

2. **輸出 → 我已儲存金鑰 → 選擇資料夾並匯出**。將封存檔儲存在專案之外。

   ![2 · 輸出 → 我已儲存金鑰 → 選擇資料夾並匯出](../media/zh-Hant/export.png)

3. **輸入 → 選擇歸檔 → 歸檔密鑰 → 驗證歸檔**。將密鑰與封存檔分開保管。清除記錄前先驗證封存檔。

4. **迴歸**。只輸入自己的封存檔。專案維持不變。

   ![3–4 · 輸入 → 選擇歸檔 → 歸檔密鑰 → 驗證歸檔](../media/zh-Hant/import.png)

**清除全部**。清除時也會刪除固定的還原點和已連接磁碟上的相關版本。

![清除全部](../media/zh-Hant/clear.png)

<a id="g-rules"></a>

## 代理程式防火牆

設定實際服務的授權期限前，先用虛構的網域測試。

1. **安全性 → 代理程式防火牆 → 智慧保護**。僅保護支援的工具呼叫和受管理的通道。

   ![1 · 代理程式防火牆](../media/zh-Hant/firewall.png)

2. **風險清單 → 詢問**。加入 `orbit.example`。這項規則也適用於 `data.orbit.example`。

   ![2 · 風險清單 → 詢問](../media/zh-Hant/threats.png)

3. **允許一次 / 目前的工作階段**。允許一次呼叫或連線，或允許至本回合或受保護的執行結束。

   ![3 · 允許一次 / 目前的工作階段](../media/zh-Hant/prompt.png)

4. **異常 → 撤銷**。明確的封鎖規則優先。

   ![4 · 異常 → 撤銷](../media/zh-Hant/access.png)

**新增規則 → 目標位置 → 通訊端口 → 持續時間** · 1 小時 / 24 小時

![新增規則 → 目標位置 → 通訊端口 → 持續時間](../media/zh-Hant/firewall.png)

**風險清單 → 檔案** · 輸入 / 導出個人清單 / 導出完整清單

**HaGeZi TIF Mini** · 下載 → 套用 → 每 8 小時更新一次

![HaGeZi TIF Mini](../media/zh-Hant/threats.png)

**管理 HTTPS → 關閉連線**。執行受保護的指令時，選用支援經過驗證的 CONNECT 代理伺服器的用戶端。此操作可能中斷傳輸，代理可重新連線

![管理 HTTPS → 關閉連線](../media/zh-Hant/connection.png)

**代理程式封鎖清單 → 封鎖檔案夾存取**。從下一次受保護的執行開始，將封鎖檔案夾及其所有內容。此規則適用於所有受保護啟動中的代理。其他應用的權限維持不變。

![代理程式封鎖清單 → 封鎖檔案夾存取](../media/zh-Hant/blocks.png)

<a id="firewall"></a>

## 決定哪些請求可以繼續進行

![一個虛構的子域請求與父域相符](../media/zh-Hant/prompt.png)

在 **安全 → 代理防火牆** 中選擇 **智慧保護**。在 **安全 → 風險清單** 中選擇 **詢問**。開啟 [目的地清單](../media/zh-Hant/threats.png)，新增 `orbit.example`，並為支援的工具呼叫設定提示策略。在本範例中，`data.orbit.example` 符合該規則。可針對本次會話暫時阻止或允許該呼叫，或透過已儲存的規則處理。當不再需要例外情況時，請移除該例外。

![代理程式防火牆](../media/zh-Hant/firewall.png) ![風險清單 → 詢問](../media/zh-Hant/threats.png)

- 使用 **監控** 來觀察連接，使用 **問第一** 來審查未知目的地，或使用 **封鎖** 來限制僅有明確許可的請求。針對欲規則的主機、端口、代理與時間範圍進行範圍設定。使用 **檔案** 來匯入或匯出清單。一個 URL 只貢獻其主機名稱。在套用或啟用自動更新前，請先檢視可選的 HaGeZi 清單。
- 對於相容的保護命令，請啟用 **管理 HTTPS**。客戶端需要已驗證的 CONNECT 代理。[結束連接](../media/zh-Hant/connection.png) 會終止 managed 流程。新增封鎖規則以防止新的受保護連接。圖片為模擬流程。
- 請另外檢查[檔案與檔案夾規則](../media/zh-Hant/access.png)。執行代理程式前，請先確認[目前的保護模式](../media/zh-Hant/firewall.png)。

![管理 HTTPS → 關閉連線](../media/zh-Hant/connection.png) ![異常 → 撤銷](../media/zh-Hant/access.png)

**此版本未包含系統層級的網路過濾器。** 規則僅適用於用戶端支援的掛鉤及受管理的通道。其他流量仍可能通過。請保留企業安全工具、VPN 和裝置管理設定。

<a id="g-skills"></a>

## 技能

若有陌生的指令稿執行，請比對事件中的技能路徑與已安裝的副本。

![技能](../media/zh-Hant/groups.png)

1. **⇧⌘K → 技能 → 應用庫** · 搜尋技能

   ![1 · ⇧⌘K → 技能 → 應用庫](../media/zh-Hant/library.png)

2. **安全性 → 技能 → 立即檢查**。Guard 會在本地檢查指令與腳本，但不會執行。請於情境中檢視警示標記。無匹配的掃描無法保證安全。

3. **啟動時掃描**。展開警告，閱讀該行前後的內容，並檢查略過的檔案。

   ![2–3 · 技能](../media/zh-Hant/skills.png)

4. **應用庫 → 移至廢紙桶**。等技能停止使用後再移除。移除副本會影響整個檔案夾與所有共用該副本的代理程式。必要時可從垃圾桶復原。

   ![4 · ⇧⌘K → 技能 → 應用庫](../media/zh-Hant/library.png)

**安全性 → 活動** · 下載並傳輸至解釋器 / 啟動或追加函數變更 / 位址已列入風險清單

![安全性 → 活動](../media/zh-Hant/suspicious.png)

<a id="g-reports"></a>

## 統計資料

用量突然增加時，請比較同一天計入與排除快取輸入後的結果。

1. **⇧⌘U → 代理與模型 → 排除快取**。針對無權杖計數的來源，請在日曆中選擇會話。

2. **活動日曆 → 每日 / 每週 / 累計** · 顯示排名

3. **資料來源與配額**。配額與所選期間無關。

   ![1–3 · 統計資料](../media/zh-Hant/statistics.png)

4. **報告 → 報告內容 → 顯示圖表 → PDF / TXT**

   ![4 · 統計資料 · PDF](../media/zh-Hant/summary.png)

**概覽 → 報告 → 完整報告**。選取所需章節或完整報告，分享前先查看預覽。

![統計資料 · TXT](../media/zh-Hant/text.png)

<a id="g-isolation"></a>

## 隔離

為 64 GiB 的虛擬磁碟及工作副本保留空間。使用不含敏感資料的測試專案。

1. **隔離 → 從 IPSW 創建 → 空資料夾 → 設定基礎系統**。安裝工具並關閉虛擬機器。

2. **選擇專案 → 執行獨立複本**。檢查 `Input` 中的隱藏檔案。在虛擬機器中執行代理程式。將結果儲存至 `Export/Project` 或 `Export/Other`，再關閉虛擬機器。

   ![1–2 · 隔離 → 從 IPSW 創建 → 空資料夾 → 設定基礎系統](../media/zh-Hant/isolation.png)

3. **檢查所選項目 → 僅限專案檔案**。確認前檢查相對路徑和輸入計畫。

4. **所有變更 → 選擇其他結果的儲存位置**。為其他結果另外選取一個檔案夾。

   ![3–4 · 檢查所選項目 → 僅限專案檔案](../media/zh-Hant/guest-import.png)

<a id="g-recovery"></a>

## 健康檢查

如果看得到代理程式卻沒有可用的快照，請在下次要求前檢查保護狀態。

1. **設定 → 健康檢查 → 保護分數 · 24 小時**。已完成的自動記錄中有完整快照的比例。

2. **復原測試**。測試使用暫時專案。測試通過不代表先前的快照均已通過驗證。

3. **歷史記錄與鍵串**。檢查金鑰與記錄的存取權限。

   ![1–3 · 健康檢查](../media/zh-Hant/health.png)

4. **正在匯出診斷資料**。僅檢視結果與數量。不包含路徑、檔案內容或金鑰。

   ![4 · JSON · 健康檢查](../media/zh-Hant/diagnostics.png)

**設定 → 健康檢查 → 導出外觀 / 實際外觀導入**

<a id="connected"></a>

## 與 Veil 連接

在 Veil 中建立掩蔽複製，啟用 Guard 保護，並於 Agent Pulse 中驗證會話。[檢視交遞流程](../media/zh-Hant/handoff.png) 以查看報告之指令、嘗試觸及原始來源以及被拒絕的紀錄。獨立的 Codex 範例記錄了三項指令，其中一項為嘗試觸及來源，另有一項為被拒絕。存取次數取決於客戶端所報告的路徑。檢視 Veil 中恢復的名稱，並另存提案。最終決定在您自己的倉庫中提交何項內容。

![AI Integrity Guard · Agent Pulse](../media/zh-Hant/handoff.png)

<a id="recovery"></a>

## 保留復原路徑

在 **還原點** 中，長時間任務前保存資料夾的當前工作狀態。在 **設定 → 儲存** 中，檢查保留期限與可用空間，或選擇外部儲存。定期快照必須有 Guard 正在運行。Time Machine 備份是另一種獨立的恢復選項。

![還原點](../media/zh-Hant/point.png) ![設定 → 儲存空間 → 管理資料](../media/zh-Hant/storage.png)

使用 **管理資料…** 來導出加密的瀏覽歷史。請將金鑰另行儲存，並在清除任何資料前確認歸檔內容正確。僅導入你信任的歸檔檔。若需報告，請選擇要分享的項目區段，而不是導出完整瀏覽歷史。

![Guard 歷史紀錄](../media/zh-Hant/archive.png) ![管理資料…](../media/zh-Hant/export.png)

<a id="shortcuts"></a>

## 快速鍵與偏好設定

在 App 中使用這些快速鍵前，請先關閉對話框。搜尋範圍為目前的列表。

- `⌘,` · 設定
- `⌘1` · 概覽
- `⌘2` · 工作階段記錄
- `⌘N` · 受保護的執行
- `⇧⌘S` · 建立還原點
- `⌥⌘G` · 保護中心
- `⌥⌘L` · 在新視窗中開啟代理總覽
- `⇧⌘L` · 代理地圖
- `⇧⌘A` · 活動動態
- `⇧⌘U` · 統計資料
- `⇧⌘K` · 技能

![快速鍵與偏好設定](../media/zh-Hant/views.png)

### 設定 → 外觀

系統 · 淺色 · 深色 · MIL

![設定 → 外觀](../media/zh-Hant/appearance.png)

### AI Integrity Guard → 檢查更新…

更新前請完成執行中的工作並儲存進度。從「應用程式」重新開啟 App 並檢查版本。

![AI Integrity Guard → 檢查更新…](../media/zh-Hant/updates.png)

### AI Integrity Guard → 提供意見回饋…

請提供版本、操作步驟與預期結果。傳送前移除私人路徑、金鑰與專案內容。

![AI Integrity Guard → 提供意見回饋…](../media/zh-Hant/feedback.png)

<a id="accessibility"></a>

## 輔助使用

**設定 → 外觀 → 輔助使用** · 選取色覺設定或單色模式。開啟形狀並提高對比。每個 App 可獨立設定。

![輔助使用](../media/zh-Hant/appearance.png)

**調色盤**

- 紅色盲

- 綠色盲

- 藍色盲

- 單色

- 使用形狀和圖樣

- 增加對比

<a id="terminal"></a>

## Terminal 與 MCP

使用擁有正在運行通道的可執行檔。這些命令會檢查註冊、儲存與恢復。

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

![CLI · --help](../media/cli.png)

開啟 **設定 → 健康檢查 → 設定 MCP**，選擇用戶端並檢查設定。重新啟動用戶端並呼叫 `guard_status`。若要使用 `guard_preflight`，請啟用 **有批准的保護任務** 並重新啟動用戶端。受保護的啟動需要完整快照，並須在 90 秒內確認。可從報告預覽匯出 PDF 或 TXT。

![健康檢查](../media/zh-Hant/health.png) ![AI Integrity Guard · MCP](../media/zh-Hant/mcp.png)

<a id="cli-reference"></a>

## CLI 參考

在「終端機」執行範例。請將大寫預留位置換成實際值，含空格的路徑請用引號括住。

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --version
"$guard" --help
"$guard" --activity "Claude Code"
"$guard" --usage
```

![CLI · --help](../media/cli.png)

| 指令 | 結果 |
| --- | --- |
| `--version` · `--help` | 檢查安裝的版本和支援的引數。 |
| `--status` | 查看通道、掛鉤和磁碟空間。如果出現 `mismatch`，請使用執行中的應用程式副本。 |
| `--health-json` | 查看進行中的記錄和快照涵蓋範圍。讀取日誌可能需要存取鑰匙圈。 |
| `--activity [AGENT]` | 統計過去 24 小時內開始且已完成的自動記錄。缺少位元組數表示未測量。 |
| `--usage` | 查看今日的權杖用量、進行中的工作階段和快取的配額。 |
| `--recovery-test` | 使用暫存檔測試復原功能。 |
| `--report pdf NEW_FILE` · `--report txt NEW_FILE` | 將摘要儲存至新檔案。 |
| `--mcp-config [--with-journal] [--workflow]` | 輸出用戶端設定。變更後重新啟動用戶端。 |
| `--mcp [--with-journal] [--workflow]` | 透過標準輸入和輸出運作的本機伺服器。按 Control-D 結束手動測試。 |

**AGENT** · Codex, Antigravity, Gemini CLI, Claude Code, Kiro, Ollama, OpenCode, Cursor, GitHub Copilot, LM Studio, Windsurf, Aider, Cline, Continue.

同一檔案在兩次執行中都有修改時會計為兩次。缺少初始快照時可能會漏掉部分變更。看到零值時，請先檢查快照涵蓋範圍。

### --mcp-monitor

`--mcp-monitor NAME -- /absolute/server [ARGS...]`

若要轉送受信任的本機伺服器流量，請先儲存原設定。只更換指令和引數，重新啟動用戶端，再查看 Agent Pulse。若要中斷連線，請還原原設定項目。

```json
{
  "command": "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp",
  "args": ["--mcp-monitor", "catalog", "--", "/absolute/path/to/catalog", "--stdio"]
}
```

用戶端可能轉送結果。請勿在引數中填入機密資訊。

<a id="mcp-tools"></a>

## MCP 工具

輸出用戶端設定。變更後重新啟動用戶端。

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

![AI Integrity Guard · MCP](../media/zh-Hant/mcp.png)

### Codex · TOML

```toml
[mcp_servers.guard]
command = "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
args = ["--mcp"]
```

| 存取權 | 結果 |
| --- | --- |
| `guard_status` | 查看通道、掛鉤和磁碟空間。如果出現 `mismatch`，請使用執行中的應用程式副本。 |

### --with-journal

```toml
args = ["--mcp", "--with-journal"]
```

| MCP | 結果 |
| --- | --- |
| `guard_coverage` | 查看進行中的記錄和快照涵蓋範圍。讀取日誌可能需要存取鑰匙圈。 |
| `guard_activity {"agent":"Codex"}` | 統計過去 24 小時內開始且已完成的自動記錄。缺少位元組數表示未測量。 |
| `guard_usage` | 查看今日的權杖用量、進行中的工作階段和快取的配額。 |
| `guard_report {"format":"txt"}` · `guard_report {"format":"pdf"}` | 文字或以 Base64 編碼的 PDF。 |

![統計資料 · TXT](../media/zh-Hant/text.png)

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | 結果 |
| --- | --- |
| `guard_preflight` | 編輯前檢查是否準備就緒。 |
| `guard_start` | 選取並確認檔案夾。等待傳回 `"snapshot": "complete"`。 |
| `guard_finish` | 在同一部伺服器上結束工作階段，並在 Guard 中查看更動。不會自動還原。 |

![工作階段記錄](../media/zh-Hant/session.png)

如果出現 `"ready": false`，請先檢查已簽署的 Guard 應用程式、儲存空間和進行中的記錄，再重試。中斷連線後，請在 Guard 中檢查初始快照。使用 Veil 時只需 `veil_start`。

用戶端可能轉送結果。請勿在引數中填入機密資訊。

這些設定只適用於此伺服器。請另外檢查用戶端的其他檔案和 Shell 權限。

### 找不到工具時

在現有設定項目中更換引數，無需新增第二部伺服器。重新啟動用戶端並查看工具列表。更新後檢查執行檔路徑。若要中斷連線，請移除設定項目並重新啟動用戶端。

<a id="offline"></a>

## 離線模式

開啟 **設定 → 隱私** 以查看 Mac 上有哪些資料會被儲存、應用程式連線時的時間點，以及如何檢視已安裝的版本。啟用 **離線模式** 可暫停更新檢查、下載、遠端完整性驗證及意見回饋。您仍可驗證當地簽署。Guard 也會暫停威脅清單的更新、IP 查詢以及透過其管理隧道的新增連線。

![離線模式](../media/zh-Hant/privacy.png)

分別在每個應用程式中啟用。它不會隔離其他代理、瀏覽器或系統服務。若要接收更新，請關閉此功能。

<a id="cancel"></a>

## 控制正在執行的任務

- 快照與回滾準備會顯示目前進行的步驟及經過時間。在回復開始前，請按取消或按 ESC。Guard 在啟動後會完成日誌提交或檔案恢復。
- 一個受保護的 CLI 或 MCP 啟動需要完整基線以及當地決策，時間需在 90 秒內完成。若通話者斷線，將會失去待處理請求。
- 中止 Time Machine 的等待會將控制權交還給 Guard。備份可在 macOS 中繼續進行。其他代理會保留其錄製內容。

![控制正在執行的任務](../media/zh-Hant/cancel.png)

結束前檢查進行中的任務。手動開啟 Guard 即可恢復保護。要求日誌摘要前，請在主視窗授權存取鑰匙圈。

<a id="release"></a>

## 版本說明

[版本說明 · v0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

[代理程式自動保護](#g-connect) · 已連接的代理程式預設啟用此選項。取消勾選會暫停自動記錄和位址檢查。重新連接後仍保留設定。

![代理程式自動保護](../media/zh-Hant/protection.png)

[重播](#replay) · 比較所有群組或依 App 合併程序。兩個 PID 可能屬於同一對話。

![重播](../media/zh-Hant/replay.png)

[輔助使用](#accessibility) · 選取色覺設定或單色模式。開啟形狀並提高對比。每個 App 可獨立設定。

![輔助使用](../media/zh-Hant/appearance.png)

### 安裝


使用開發者 ID DMG 檔案於 Apple Silicon 與 macOS 14 或更新版本。先完成錄製。該應用程式顯示 0.24.2.1。其下載使用四段式版本 0.24.2.1 以實現自動更新。請使用下載資料夾中的影像與相鄰的校驗和檔進行驗證。

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

安裝後請檢查可用空間及快照覆蓋範圍。僅靠活動日誌無法還原檔案。

![AI Integrity Guard → 檢查更新…](../media/zh-Hant/updates.png)
