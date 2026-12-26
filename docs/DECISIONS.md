# Fork 決策紀錄 (DECISIONS.md)

## 2026-12-26：CI 只在 Windows 跑

維護者只使用 Windows（2026-12-22 決定不維護 macOS 與 Linux）。Linux 那一份已移除；`tools/dev_check.ps1` 在 Windows 跑同一套檢查。 Android 建置仍在 Linux runner：它產出 APK，與維護者用哪種電腦無關。

**重審條件**：要在 Linux 或 macOS 上實際使用時。

## 2026-12-21：上游 issue #86 不採用新增接口預設

- **來源與需求**：[上游 issue #86](https://github.com/jev-chat/jev-chat-jarvis/issues/86) 要求在回覆與視覺接口加入 AI/ML API 預設，判斷接口不變。網頁讀取失敗，原文依指揮者於 2026-12-19 以 GitHub API 查得的 JSON 快照核對。
- **官方資料與相容性**：issue 提供[官方網站](https://aimlapi.com)及[金鑰管理頁](https://aimlapi.com/app/keys)，並聲明 Base URL 為 `https://api.aimlapi.com/v1`、使用 OpenAI 相容的 `/chat/completions`。本次另查[官方 Text Models 文件](https://docs.aimlapi.com/api-references/text-models-llm)，確認列出相同端點，且示範使用 OpenAI SDK 呼叫。因此文件層面可確認 OpenAI Chat Completions 相容；本 fork 的回覆、視覺實際呼叫與模型可用性均未查證。
- **裁決：不採用**。維持 2026-09-25 的接口預設白名單：OpenRouter、Vercel AI Gateway、TypeSafe、OpenCode Zen 與自定義；本項不符合既定範圍。自定義接口已是手動設定入口，不另加具名預設，也不匯入提案分支的金鑰繼承或重導向實作。本次不改程式，不新增實作待辦。
- **水位**：`reviewed_issue_through` 由 82 推進到 86，`reviewed_date` 更新為 2026-12-21；PR 水位、release 水位與 `track: release` 維持不變。移除 ROADMAP 對應分診列。
- **重新考慮條件**：維護者明確調整接口預設白名單時，再評估設定、金鑰隔離與視覺相容性。

## 2026-11-09：審查上游 PR #83–#85（無新 release、無新 commit）

Upstream check 轉紅的原因是 3 個新 PR；上游仍無 `v1.7` 之後的 release，`main` tip 仍是 `bd3fe42`（與 2026-10-25 登記的 18 個未隨 release 抵達的 commit 同一批），`reviewed_through`／`reviewed_release` 不動，`reviewed_pr_through` 由 78 推進到 85，`reviewed_date` 為 2026-11-09，issue 水位 #82 不變。逐項證據見 [`UPSTREAM.md`](UPSTREAM.md) 2026-11-09 一節。

- **不採用**：#83（日文 README，上游文件）、#85（英文 README 接口順序，已關閉未合併）。
- **不採用 #84**（通用幾何適配器，讓任何 App 自動出現懸浮窗）：它把範圍從 LINE＋X 擴大到所有 App，與「沒有適配器的 App 只能手動截圖識別」的既有設計相反，是產品範圍決定；且作者自述未實機驗證、群組暱稱會被當成訊息；微信雖仍被 `BLOCKED_PKGS` 擋在適配器查表之前，但採用後防線不應變成單點。
- **重新考慮／觸發條件**：#84 合併並隨新 release 抵達，且維護者要把支援範圍擴到 LINE、X 以外時。
- **未做**：沒有程式碼變動，沒有 `DIVERGENCE.md` 新列；`c57ecc1` 之後那 18 個 `main` commit 與 `app/`→`cn/app/` 路徑對映仍留給下一個 release 審。

## 2026-11-08：半自動「換回覆對象後是否重跑」的語意定案（只針對當前訊息有效結果重跑）

- **檔案與行號**：[`wingman/__main__.py:161-177,227-232`](../wingman/__main__.py)、[`wingman/app/overlay.py:936-938`](../wingman/app/overlay.py)、[`wingman/app/pending.py:35-54`](../wingman/app/pending.py)、[`tests/test_wingman_pending.py`](../tests/test_wingman_pending.py)
- **問題描述**：
  1. `CHANGELOG.md` 1.4.11 記載「半自動時換回覆對象不會自動重跑，除非該會話已經分析過」，但原先在收到新訊息時未清空 `chat["result"]`，導致歷史上曾經點過「分析」的會話在收到新訊息處於 pending 狀態時，若使用者變更回覆對象，會意外自動觸發模型分析，違背半自動模式省 token、不自動呼叫模型的初衷。
  2. 收到新訊息（包含自己回覆）時清空 `chat["result"] = None`，亦會使 `Overlay` 透過 `result_of`／`show_cached` 恢復的快取結果在切換會話時變為空白；需定案此快取清理是否符合預期。
  3. 自己回覆後變更回覆對象時，若只依據歷史是否有對方訊息與 `chat["result"] is None` 判斷，會導致「分析」按鈕與 pending 狀態錯誤復現。
- **結論**：
  1. 定案為**只針對當前這則訊息有效結果重跑**：收到新訊息時將 `chat["result"]` 設為 `None`；半自動模式下只有當前訊息已分析產生結果且尚未收到任何新訊息時，換對象才自動重跑。
  2. **`result_of`／`show_cached` 快取清空為預期行為**：新訊息（對方發言或我方回覆）代表前一輪對話週期結束，舊候選建議已失效；切換會話時不應在畫面上殘留已過時的建議，顯示對應狀態（等待對方新訊息／等待分析）符合半自動生命週期。
  3. **變更對象僅在真正 pending 時更新提示**：`on_target_change` 改為僅在 `ov.is_pending(title)` 時更新待分析對象提示，避免自己回覆後（已非 pending）變更對象錯誤重新叫出「分析」按鈕。
- **理由**：
  1. 新訊息進來時，舊分析結果已失效，此時換回覆對象僅代表挑選待分析對象，應維持 pending 顯示、不主動呼叫模型。
  2. 只有當使用者已按下「分析」產生有效候選結果、且尚未收到任何新訊息時，使用者變更對象才代表希望重新產生對應新對象的候選回覆，此時才以新對象自動重跑。
  3. 新增 `should_rerun_on_target_change` 純函式與釘住行為之單元測試，並由單元測試釘住 `drain()` 清空 `chat["result"]`、防止重跑與避免 pending 復現之先紅後綠驗證。
- **重新考慮／觸發條件**：維護者明確要求調整半自動流程互動行為時。

## 2026-11-05：Actions 已升級

- `actions/setup-java` 已由 6.1.0 升級至 6.2.0，`github/codeql-action` 已由 4.39.1 升級至 4.39.3；`ci`、`codeql`、`release` workflow 已改釘對應版本的 commit SHA。
- 移除三筆 Actions 暫緩，維持 `.github/dependency-deferrals.json` 的 `deferrals` 為空。

## 2026-10-30：上游 Android 觀察清單項目分診（登記不修結論與觸發條件）

深掃報告指出上游 Android 程式碼的三項潛在缺陷與防禦不足處。經評估，本 fork 決定**暫不修**（維持上游行為，列入觀察清單），避免無端增加 [`docs/DIVERGENCE.md`](DIVERGENCE.md) 的分岔維護負擔；後續處理條件已同步記於 [`ROADMAP.md`](../ROADMAP.md) 中期規劃。

1. **`JudgeClient.postDecisions` 對任何 4xx 都重送**
   - **檔案與行號**：[`app/src/main/java/com/jev/probe/jev/JudgeClient.kt:73-90`](../app/src/main/java/com/jev/probe/jev/JudgeClient.kt)
   - **問題描述**：若請求帶有 `background` 或 `history`，在遭遇任何 4xx（`e.status in 400..499`）時，原邏輯會嘗試以不帶背景與歷史的純淨 state 重送一次。此防禦性重試旨在避免後端不識別新欄位，但對 401（未授權／無效金鑰）、403、429（限流）或 404 等客戶端錯誤無差別重送，浪費網路往返且在金鑰失效或限流時無益。
   - **結論**：**暫不修**（維持上游行為，列入觀察清單）。
   - **理由**：一般一對一會話中 `background` 與 `history` 多為空，且實機正常配置下 401/429 罕見；修改上游持有檔會增加一列分岔登記。
   - **重新考慮／觸發條件**：維護者明確指示修復，或實機實際遭遇金鑰錯誤／限流重複打擊時，改為僅對特定 4xx（如 400/422）重送，排除 401/403/429。

2. **`HttpJson.post` 吞 `InterruptedException`**
   - **檔案與行號**：[`app/src/main/java/com/jev/probe/jev/HttpJson.kt:77、97-100`](../app/src/main/java/com/jev/probe/jev/HttpJson.kt)
   - **問題描述**：429/529 退避的 `Thread.sleep`（:77）位於 try 區塊內，其 `InterruptedException` 被 :97 的通用 `catch (e: Exception)` 吞掉、包裝成 `ApiException` 後清掉中斷旗標並繼續重試與退避，既未重新中斷執行緒（`Thread.currentThread().interrupt()`）亦未向上拋出，導致外部取消時執行緒無法即刻響應。catch 區塊內的退避（:96、:100）不受影響：那裡丟出的中斷例外會直接往外拋。
   - **結論**：**暫不修**（維持上游行為，列入觀察清單）。
   - **理由**：本 fork 已於 2026-10-25 在 `JevClient` 頂層實作 120 秒硬逾時（`HardTimeout.kt`）控制單輪總時長；重試退避 sleep 期間發生外部取消的機率極低。修改底層共用網路模組會產生分岔成本。
   - **重新考慮／觸發條件**：維護者明確指示修復，或實機 UI 出現取消後執行緒無法及時中斷釋放時，在 catch 區塊恢復中斷旗標或直接拋出。

3. **`ReplyClient.parseThree` 取第一個 `[` 到最後一個 `]`**
   - **檔案與行號**：[`app/src/main/java/com/jev/probe/jev/ReplyClient.kt:99`](../app/src/main/java/com/jev/probe/jev/ReplyClient.kt)
   - **問題描述**：候選回覆解析使用 `content.indexOf('[')` 與 `content.lastIndexOf(']')` 截取 JSON 陣列。若模型在前文包含方括號（如「好的[笑]：\n["1", "2", "3"]」），會導致截出的子字串非合法 JSON 陣列而解析失敗，退回逐行備援解析。
   - **結論**：**暫不修**（維持上游行為，列入觀察清單）。
   - **理由**：目前提示詞與支援之主流模型輸出格式穩定，少見前置表情符號方括號；且已有 `ReplyLineParser` 兜底機制。
   - **重新考慮／觸發條件**：維護者明確指示修復，或實機遇到特定模型頻繁吐出前置方括號干擾候選解析時，比照 Windows 版 `draft.py` 改進括號配對與邊界定位邏輯。

## 2026-10-25：審查上游 v1.7，採用 #74 與 #71 的穩定性做法

上游 v1.7（`45a0876..c57ecc1`，42 個 commit）逐項分診記在 [`UPSTREAM.md`](UPSTREAM.md) 2026-10-25 一節；`reviewed_through` 推進到 `c57ecc1`、`reviewed_release` 為 `v1.7`，水位 PR #78／issue #82。

- **採用**：#74（請求體明確 `stream:false`）；#71 的截圖回呼與 OCR 裁切離開主執行緒（專用單執行緒池，結果 post 回主執行緒）；每輪分析的 120 秒硬逾時，改在 `JevClient` 實作（`jev/HardTimeout.kt`）而不是照抄上游寫進 `ChatCaptureService` 的版本，因為本 fork 的 `worker` 只有 2 條執行緒，DNS 卡住一條就會餓死全部。
- **不採用**：WhatsApp、Soul、抖音（範圍是 LINE 與 X）；常駐卡片與 `NewMessageGate`（與「懸浮窗不自己展開、半自動分析」的定案衝突）；「回覆語言跟隨對方」（本 fork 回覆一律繁體中文）；`ConversationSession`（本 fork 以 run 序號＋標題＋前景套件綁定會話，已涵蓋 #61／#64）。觸發條件逐項寫在 `UPSTREAM.md`。
- **驗證限制**：截圖與 OCR 的執行緒改動只有編譯與單元測試（CI 的 Android build），沒有實機驗證；`HardTimeout` 有 JVM 單元測試。
- **版號**：不發版，沿用 1.4.x 序列；`CHANGELOG` 記在「未發佈」。
- **下次審查必讀**：上游 `c57ecc1` 之後把 Android 搬到 `cn/`，並新增 `global/`，路徑對映見 `UPSTREAM.md`。

## 2026-09-30：上游 PR #66–#71、issue #65–#72 審查（無新 release）

上游仍無 `v1.4` 之後的 release，`reviewed_through`／`reviewed_release` 不動。4 個 PR 與 4 個 issue 全部不採用或暫緩，逐項證據見 [`UPSTREAM.md`](UPSTREAM.md) 2026-09-30 一節；#71（Soul／面板／OCR 加固）為 adoption pending：未合併、與本 fork 1.4.5 會話綁定重疊、Android 行為無法在本機 Windows gate 驗證。水位推進至 PR／issue #72。

## 2026-09-30：暫緩 AndroidX Core 1.19，避免重開不可建置的 PR

後續 PR #4 將 Gradle wrapper 單獨升到 9.8.0；Android 建置、Windows gate、
CodeQL 均通過。`gradlew.bat` 使用 `.gitattributes` 指定的 CRLF 工作目錄換行，
儲存於 Git 的內容正規化為 LF，避免每次檢出後顯示為未提交修改。

Dependabot PR #3 同時把 `androidx.core:core-ktx` 從 1.13.1 升到 1.19.1，
並把 Gradle wrapper 從 9.7.1 升到 9.8.0。Android CI 在
`:app:checkDebugAarMetadata` 失敗：Core 1.19.1 要求 `compileSdk` 至少 37，
本 fork 目前使用 35。PR 未通過 Android 建置，因此不合併。

暫時忽略 `core-ktx` 的一般小版升級（包含可能相容的 1.14–1.18），
保留 Gradle 其他更新的提案；最晚 2026-10-31 重新檢視此規則。
安全 PR 仍須逐筆評估，必要時先遷移 `compileSdk`。
等 Android SDK／AGP 與 `compileSdk` 遷移完成，並在 CI 跑過
`testDebugUnitTest`、`assembleDebug` 後移除忽略規則，再審 Core 1.19。

本文件記錄本 fork 相對於上游的所有架構決策、取捨與已審核變更。

## 2026-09-24: Fork 建立與 Windows 開發環境初始化

- **背景**：Fork `jev-chat/jev-chat-jarvis`，建立 Windows-first 治理與自動化驗證機制。
- **基準版本**：fork 點為上游 `main` `a3026e2`（`v1.4` 之後 7 個文件類 commit，已隨 fork 一併納入）；
  `reviewed_through` 記 `a3026e2`、`reviewed_release` 記 `v1.4`。
- **治理決策**：
  1. 對外只打維護者的 repo（`SanHsien/jev-chat-jarvis`），嚴禁自動向上游開 PR 或 push。
  2. （2026-09-24 稍後推翻，見下方「移除微信與飛書」）上游 `CLAUDE.md` 原樣保留，fork 規則放 `AGENTS.md`，由 `.claude/CLAUDE.md` 匯入。
  3. 建立 `tools/dev_check.ps1`：密鑰掃描、ruff、pytest、連結、分岔登記、上游查驗；完整版加跑 `gradlew :app:assembleDebug`。
     機器相關路徑（JDK / SDK / Gradle home）由 gitignore 的 `env.ps1` 提供。
  4. 上游 tag 為兩段式（`v1.3`、`v1.4`），`check_upstream_updates.py` 的版本解析放寬為 `major.minor[.patch]`。
  5. 採 `release` 追蹤模式（上游 `main` 每日多次文件類 commit）。PR 水位 `#54` 以 `refs/pull/*` 取得；
     issue 與 PR 共用編號，水位先同設 `#54`，首次 `gh` 查驗後再校正。
  6. 建立每週自動執行的 `upstream-check.yml`，對齊 `hypit` fork 的上游查驗水位線架構。

## 2026-09-24: 比照全 fork 艦隊補齊維護面

- **做法**：機械比對 54 個 SanHsien 公開 repo 的根目錄與 `.github`、`tools`、`docs` 結構，
  補上 ≥ 半數 repo 共有且適用 Android 專案的檔案；範本取最接近的 fork `commerce-agents`
  （分岔登記表 + 檢查器 + 合約測試）。
- **不照抄的部分**：
  - `CHANGELOG.md` 是上游產品檔（簡中版本紀錄），不改寫成 fork 的雙語 CHANGELOG；fork 歷史記在本檔。
  - 依賴新鮮度檢查只管 fork 自有的 `requirements-dev.txt` 與 Actions pin；Gradle 依賴交給 Dependabot `gradle`。
  - ruff 排除 `tools/jev/`（上游校準腳手架，跟上游風格）。
  - 決策與同步文件從 `docs/fork/` 移到 `docs/`，與艦隊多數 repo 一致。
- **CI**：Linux 跑維護工具與 `assembleDebug`；Windows 跑 `dev_check.ps1 -Quick -SkipUpstream`；
  上游變動不讓 CI 變紅（交給每週 `upstream-check.yml`）。

## 2026-09-26: 懸浮窗不自動展開；Windows 版也改半自動

- **背景**：實際使用時，捲動 LINE 對話會讓內容簽章改變，半自動模式的 `showPending()` 每次都把面板展開，擋住聊天。
- **決策**：Android 偵測到新內容只顯示懸浮球（`showIdle`），面板從不自己展開；點懸浮球時 `OverlayController.onPanelOpened`
  請服務依 `currentSnapshot` 解析分析對象（`focusSpeaker()`，沒有就用標題）並呼叫 `showPending()`，按「分析」才呼叫模型。
  已有分析結果時點懸浮球照舊顯示結果。Windows 版比照：`settings.auto_analyze()` 預設關，新訊息只 `set_pending()`（狀態列顯示分析對象 +「分析」按鈕），
  按了才 `start_analyze()`；半自動時換回覆對象只在已分析過時才重跑。
- **取捨**：多一次點擊換不被打擾、省 token；需要全自動可在設定打開。

## 2026-09-25: `main` 改為單一根 commit

- **背景**：先前的 squash commit 以兩個上游（`45a0876`、`946d3d1`）為父，GitHub 因而顯示 143 個 commit（上游 83 + 60）。維護者要求只留本 fork 的歷史。
- **決策**：`main` 改為沒有父的單一根 commit。上游基準只以 SHA 記錄（`tools/upstream_baseline.json`、`docs/DIVERGENCE-windows.md`）；
  `check_divergence.py` 在本機沒有基準 commit 時自動 `git fetch <上游> <SHA>`（`fetch_base_commit()`，有測試）。上游改寫歷史時不再需要 `merge -s ours`。
- **代價**：`git merge upstream/main` 沒有共同祖先，不能直接合併；本 fork 本來就逐筆分診後手動套用，影響不大。

## 2026-09-25: Android 預設改為半自動分析

- **背景**：維護者認為每則對方訊息都自動分析會浪費 token；很多訊息（貼圖、照片、「好」「哈哈」）不需要分析。
- **決策**：`Prefs.autoAnalyze` 預設改 `false`，升級時由 `switchToSemiAutoOnce()` 關掉一次（之後使用者再打開就尊重）。
  偵測到對方新訊息時 `OverlayController.showPending()` 展開面板，顯示分析對象（`focusSpeaker()`，沒有就用會話標題）與最新一則訊息，
  按「分析」才走 `onManualAnalyze`，按「略過」收起；貼圖／照片另提示「通常不必分析」。OCR 模式自動分析仍需兩個開關都開。
- **取捨**：多一次點擊換省 token；想要全自動的人到設定打開即可。

## 2026-09-25: 匯入 Windows 版（`wingman/`）

- **背景**：維護者要把上游 Windows 版（`jev-chat/jev-chat-windows`）fork 進本 repo。原版只支援微信（截取 `Weixin.exe` 視窗並自動貼上），
  與硬約束 7 衝突；起草預設多為白名單以外的來源；發布包含 GPLv3 元件。
- **決策（維護者選 A）**：`git subtree add --prefix=windows`（不 squash，保留歷史）；刪除原版目標聊天軟體的採集、填入、探針與宣傳圖，
  改為只認 `LINE.exe`；起草改白名單；介面 `s2twp`；產品名與 exe 改為「對話副駕」／`chat-wingman`。
- **同日補充**：說明整合進根目錄 README 與 PRIVACY（不只放在 `windows/`）；Windows zip 附在與 APK 同一個 Release（repo 只留最新 Release，不另開）；檢查更新改查本 repo。
- **未驗證**：LINE 電腦版的訊息區定位、我／對方顏色判斷、輸入框位置都沿用原版規則，未實機驗證；
  驗證前 `fill.py` 只寫剪貼簿。需要維護者在 Windows 上實際跑一次（可開「除錯檢視」看辨識框）。
- **再補充（維護者要求「整個融合進 repo」）**：不再保留 `windows/` 子專案結構：`app/`、`core/`、`main.py` 成為 `wingman/` 套件（`python -m wingman`，import 改 `wingman.app`／`wingman.core`），
  `requirements.txt` → `requirements-windows.txt`，`jev.spec`／`build.bat`／`demo.py` → `tools/windows/`，上游 `LICENSE`／`NOTICE` → `docs/licenses/jev-chat-windows/`，
  `.gitignore` 併入根目錄，README 刪除（說明在根目錄 README），圖示改由新 logo 產生（`docs/images/wingman.ico`）。因檔案搬家，跟進上游改用 `git diff` 比對後手動套用（見 `DIVERGENCE-windows.md`）。
- **根目錄工具**：ruff 排除 `wingman/`、`tools/windows/`（跟上游風格）；`.github/workflows/windows.yml` 在 windows-latest 跑自測並打包 artifact。

## 2026-09-25: 接口預設白名單；補齊上游出處標示

- **背景**：維護者決定接口預設只保留 OpenRouter、Vercel、TypeSafe、OpenCode Zen 與自定義，其餘服務商的預設、模型相關程式碼與說明移除。
  上游 NOTICE 要求再散布時保留 LICENSE／NOTICE，並在「關於」頁、說明文件或發布頁註明出處，且不得暗示原作者出品。
- **決策**：
  1. 移除博查 Jev、DeepSeek（官方與 `deepseek/*` 模型）、阿里雲百鍊／通義（含 `qwen*` 模型）的預設、常數與說明；
     回覆／視覺預設模型改 `google/gemini-2.5-flash`（已在 Vercel 目錄，由 `check_vercel_models.py` 每週確認）。
  2. `Prefs.dropRemovedVendors()` 一次性遷移舊設定：指向已移除主機的接口改 Vercel 並清掉該接口金鑰（金鑰屬於已移除的服務）；
     OpenRouter／Vercel 上的 DeepSeek／Qwen 模型換成該接口預設；自訂接口的模型尊重使用者，不動。不在執行期封鎖這些主機。
  3. 上游 README 截圖（微信群、真人暱稱頭像、簡中、DeepSeek）與吉祥物 logo 刪除，改用本 fork 的 `logo.svg`，App 圖示同步。
  4. 出處：README 開頭加「基於 Jev 聊天助手（連結）二次開發」；設定頁「關於與隱私」加出處、上游連結與 APK 內附的 LICENSE／NOTICE；
     release 說明自動附出處。
- **改名（2026-09-25 維護者決定）**：App 名稱、首頁標題、常駐通知、README 標題改為「LINE 對話副駕」（英文 LINE Chat Copilot），同日再改為不限 LINE 的「對話副駕」（英文 Chat Wingman；避開 Copilot 商標），
  不再以上游名稱當產品名；套件名 `com.jev.probe`、repo 名與 APK 檔名不變（可覆蓋升級）。「Jev」仍指判斷模型，出處聲明照舊寫上游名稱。
- **OpenCode Zen 保留**：在白名單內。
- **對外措辭**：文件只陳述白名單，不寫排除理由、不點名其他服務商（維護者要求，2026-09-25）。

## 2026-09-24: 判斷接口預設 Vercel，次選 OpenRouter

- **背景**：維護者主要用 Vercel AI Gateway。上游已有 Vercel 判斷預設，但回覆／視覺沒有，
  而回覆／視覺的金鑰會繼承判斷接口 → 判斷選 Vercel 時，繼承來的 Vercel 金鑰會被送到 OpenRouter 而失敗。
- **決策**：回覆與視覺各加 Vercel 預設（`https://ai-gateway.vercel.sh/v1`，`deepseek/deepseek-v3.1` /
  `google/gemini-2.5-flash`），全新安裝三路一次性預設 Vercel；已有任何設定的安裝一律不動。
- **未驗證**：兩個 Vercel 模型 ID 未在真機以「測試回覆／測試視覺」按鈕驗過；失敗時在設定頁改模型即可，不需改碼。

## 2026-09-24: LINE 支援路線

- **現況**：無適配器的 App 已可用懸浮球選單「截屏識別一次」整屏 OCR，LINE 手動可用。
- **自動模式**：`LineAdapter` 骨架先行，`VERIFIED = false` 且未驗證前不加入 `adapters`，
  行為與無適配器 App 完全相同。需要一份 LINE 聊天室的 `uiautomator dump` 才能定案（讀節點／OCR／不可行三選一）。
- **電腦版 LINE**：不在本 repo 範圍（Android only）；可行路線是移植上游姊妹專案 `jev-chat-windows`
  的「視窗截圖 + 本機 OCR」做法，另開 repo 評估。

## 2026-09-24: Dependabot #1／#2 以合併驗證方式納入（AGP 9、Gradle 9）

- **問題**：Dependabot 把 AGP＋Kotlin（#1）與 Gradle wrapper＋AndroidX（#2）拆成兩個 PR，各自都不可能綠：
  AGP 9 需要 Gradle 9，而 Gradle 9 跑不動 AGP 8.7。兩個 PR 的 CI 也跑在修好 Linux 建置之前的舊 main 上。
- **驗證**：在暫時分支 `verify/gradle-deps` 合併兩者，CI 報 `The 'org.jetbrains.kotlin.android' plugin is no
  longer required for Kotlin support since AGP 9.0`；移除該外掛、`kotlinOptions` 改為頂層
  `kotlin { compilerOptions }` 後 `assembleDebug` 通過。
- **決策**：以一個 commit 併入 main，六個上游檔案登記進 `docs/DIVERGENCE.md`；關閉 #1、#2；
  Dependabot 的 gradle 改成單一群組，避免再拆出兩個必紅的 PR。
- **未驗證**：只驗證到編譯與打包；沒有在真機跑過升級後的 APK。

## 2026-09-24: 移除微信與飛書、LINE 為本 fork 主線、版本號

- **決策**（維護者指示）：刪除微信與飛書的適配器、相關程式碼與說明；README 只留繁中與英文且內容一致；
  LINE 支援明示為本 fork 原創。
- **連帶處理**：
  - 無障礙服務原本註冊成 `com.google.android.accessibility.selecttospeak.SelectToSpeakService`，
    這個偽裝只為了讓微信吐出節點樹；改為直接註冊 `com.jev.probe.capture.ChatCaptureService`，設定檔改名
    `config_accessibility.xml`。舊版使用者升級後需要重新開啟無障礙。
  - 微信沒有了適配器就會變成「未適配 App」，手動 OCR 會截它的畫面，而上游實測這會觸發微信的帳號風控。
    因此保留 `BLOCKED_PKGS = setOf("com.tencent.mm")`：不顯示懸浮球、不讀、不截圖。這是保護措施，不是微信支援。
  - 逐氣泡 OCR（`BubbleRect`）原本只給飛書用，但 LINE 若是「氣泡畫出來」的情況也需要，保留為通用機制，
    重新量測改由對應適配器的 `extract` 提供。
  - 上游 `CLAUDE.md`（大量微信／飛書實測紀錄）改寫為只匯入 `AGENTS.md`；仍然適用的產品硬約束與 QQ／X／OCR／知識庫背景整理進 `AGENTS.md`。
  - 刪除上游的 `apk/`（內含微信／飛書的預建 APK）、`site/`（上游官網）、`docs/{acceptance,probe_spec,v1.3-*}.md`（上游內部規劃）、
    微信群／公眾號／打賞 QR 圖片。CI 改為上傳 debug APK 當作取得 APK 的方式。
  - `CHANGELOG.md` 改為本 fork 的雙語變更紀錄；`CONTRIBUTORS.md` 保留上游原作者署名並加上本 fork 維護者。
  - `check_divergence.py` 支援目錄（結尾 `/`）與 glob 登記列，讓整批刪除用一列登記。
- **版本號**：`versionName` = `上游主.次.fork 序號`（`1.4.0` 起），`versionCode` = `上游 versionCode × 100 + fork 序號`（`500`）。

## 2026-09-24: 再移除 QQ、取消微信封鎖

- **決策**（維護者指示）：移除 QQ 適配器與說明；取消 `BLOCKED_PKGS`（上一節保留的微信封鎖作廢）。
- **影響**：微信、QQ、飛書現在都是「未適配 App」：懸浮球照常出現，可以手動「截屏識別一次」。
  上游實測截取微信畫面可能觸發其帳號風控；是否在微信裡使用手動 OCR，由使用者自行判斷。
- 目前自動模式只剩 X；LINE 自動模式等真機驗證。

## 2026-09-24: 上游分診、Release 發佈

- 上游全部分支（6）、PR（19）、issue（35）逐筆分診，結論與重看條件記在 `docs/UPSTREAM.md`〈分診紀錄〉；
  水位推到 PR／issue #55。
- 採用上游未合併 PR：#6（會話去重含標題）、#21（回覆開頭數字）、#32（簽章路徑）、#35（服務連線健康）。
  連同上游附的 JUnit 測試併入，CI 的 Android job 加跑 `testDebugUnitTest`。
- 暫緩：#22、#23、#45（衝突面大且需真機），各自寫明重看條件。
- 因為取消了微信封鎖，而上游 issue #42／#47／#52 回報截取微信會導致其防截圖，README 加上警告。
- Release：`release.yml` 以 tag 或手動版本號觸發，tag 必須等於 `versionName`；有簽章 secrets 發正式 APK，
  否則發 debug APK。`v1.4.0` 已以 debug APK 發佈。

## 2026-09-24: 恢復微信封鎖；有使用者回報支撐的保護措施不得未經確認移除

- **決策**（維護者指示）：恢復 `BLOCKED_PKGS = setOf("com.tencent.mm")`，1.4.2 發佈。
- **檢討**：前一輪依「不用設微信封鎖」直接移除，只在事後的報告裡提到風險。維護者要求：
  凡是有上游使用者回報支撐的保護措施，移除或放寬之前要先說明風險與出處、取得明確同意。已寫進 `AGENTS.md` 硬約束 8。

## 2026-09-25: 完成 LineAdapter

- **依據**：維護者提供的 LINE 1:1 聊天室 `uiautomator dump`（1440×3120，繁中介面）。節點未混淆、正文有文字，走「讀節點」路線，不需 OCR。
- **設計**：規則抽到 `LineExtractor`（只依賴 `UiNode` 介面），`LineAdapter` 包裝 AccessibilityNodeInfo；
  如此能用 dump 檔在 JVM 上測試。測試資料保留 id、層級與座標，姓名與內容換成假資料（公開 repo）。
- **「我／對方」**：用訊息列內的標記節點判斷，不用頭像（同一人連續第二則沒有頭像）；沒有標記才看幾何位置。
- **照片／貼圖**：以「[照片]」「[貼圖]」帶入，讓判斷知道對方傳了東西；對方最後傳貼圖也會觸發分析。
- **未驗證**：群組聊天（可能有發送者名稱節點）、其他語言介面、檔案與語音訊息、實機填入。

## 2026-09-25: 正式簽章啟用、群組聊天的現況

- 維護者在本機用 `tools/new_signing_key.ps1` 產生 RSA 4096 金鑰（`%USERPROFILE%\jev-signing\`）並寫入 4 個 `JEV_*` secrets；
  v1.4.3 是第一個正式簽章的 Release。金鑰備份由維護者負責。
- 群組聊天：上游沒有群組專屬邏輯（上游 README：「群聊按一對一分析，『對方』與關係設定對群聊不準」），
  所有非我方訊息一律當成同一個「對方」，不記發送者。本 fork 的 `LineExtractor` 目前同樣如此，群組畫面也尚未 dump 驗證。

## 2026-09-25: 群組聊天分辨發言者

- **做法**：`Msg` 加 `speaker`；LINE 從頭像 content-desc 取名、連發沿用、我方訊息後重置（寧可未知也不猜錯）；X 用發件人名稱。
  `core/GroupChat.kt` 判定群組（≥2 位具名發言者或標題帶人數）與分析對象（對方最新一則的發言者）。
- **Jev 判斷**：只有群組才在 state 加 `name`、`participants`、`focus_person` 與一句英文說明（「the other person」指 focus_person）；
  一對一 state 與校準時逐字相同，題目本身不改。
- **未驗證**：沒有 LINE 群組的真機 dump；頭像 content-desc 的格式是依 1:1 dump 推定群組相同。拿到群組 dump 後要加測試案例。

## 2026-09-25: 上游第二輪分診、#61 修正、repo 只留 main 與最新 release

- 上游第二輪分診記在 `docs/UPSTREAM.md`（水位 #63）：上游 `main` 新 commit 全是文件／官網，不採用；
  上游關閉了多數舊 PR，已採用的 #6／#21／#32／#35 轉為長期分岔。
- 修正上游 issue #61（1.4.5）：分析 run id 綁定對話、候選只填進原對話、分析中的新訊息補跑、暫時標題不借用別人的名字。
- 維護者指示 repo 只留 `main`、最新 release 與其 tag：新增 `repo-cleanup.yml`（手動或發版後自動）；
  開著 PR 的分支（如 Dependabot）保留並提示，因為刪掉會讓 PR 被關閉。之後不再推送工作分支。

## 2026-09-25: 上游改寫歷史，重新錨定基準

- 上游 force-push 改寫了整段歷史：本 fork 的基準 `a3026e2` 已不在上游，`v1.4` tag 也指向新歷史的 `4ff8407`。
  新歷史中 `45a0876`（「docs: 在安装说明中明确 ARM64 架构要求」）與 `a3026e2` 的 tree 完全相同。
- 處理：`git merge -s ours --allow-unrelated-histories 45a0876`（檔案不變，只讓新歷史成為祖先），
  `reviewed_through` 改為 `45a0876`；審核的版本仍是 `v1.4`，分岔登記的比對結果不變（tree 相同）。
- `check_upstream_updates.py` 新增 `history_rewritten()`：基準不在上游歷史上時直接報錯並說明處理方式，
  不再把上游整段歷史列成待審。
