# 路線圖

> 本 repo 後續工作的單一真相源。做完一項，就在同一個 commit 刪掉那一列；新工作只加在這裡。
> 現況段的數字是 2026-12-09 依 `main` `514c7a1` 查的快照，開工前先重查 GitHub。

## 現況

LINE（Android 與 Windows）的對話副駕 fork，上游是 `jev-chat/jev-chat-jarvis`。2026-12-09 `gh` 查：無 open issue／PR、Dependabot 告警 0；當天合併了三個 Dependabot 升級（#21 ruff、#22 android 群組、#23 github-actions 群組，`b8da31e`），合併後的 CI 查詢當下仍在執行，沒有結論；`621dc1f`（12-06）的 CI 與 CodeQL 成功，但排程的 Upstream check 於 2026-12-07 失敗（原因見近期表）。最新 release 仍是 v1.4.11（2026-09-26）；`CHANGELOG.md` 的 `[未發佈]` 累積了其後的修正與 120 秒硬逾時，尚未發版。上游已審到 v1.7（`c57ecc1`），PR 分診到 #85、issue 到 #82（2026-11-09，`tools/upstream_baseline.json`）。Windows 版半自動換對象重跑語意已於 2026-11-08 定案並實作；2026-11-22 修了 Anthropic 協定起草一律 400 的問題（不再送 `temperature` 與手動 thinking budget，`864e5d1`、`d82e60f`），該修正只有單元測試、沒有以真實金鑰呼叫過，也還沒寫進 `CHANGELOG.md`。Android 截圖／OCR 執行緒與逾時只有編譯加單元測試，沒有實機驗證（`REVIEW.md` 未驗證段）。

## 近期：可以直接動手
| 項目 | 為什麼 | 驗收方式 | 建議執行者 | 證據 |
| --- | --- | --- | --- | --- |
| 實機驗收 `[未發佈]` 的 Android 改動，通過後發 1.4.12 | 截圖回呼與 OCR 改到背景執行緒、判斷／候選 120 秒硬逾時、`stream:false` 都只有編譯＋單元測試；發版前需有人在手機上跑過 | 在實機的 LINE 完成一輪「分析→填入」；斷網或 DNS 卡住時 120 秒內顯示逾時而非一直轉圈；並補記 `864e5d1` 的 Anthropic 協定修正，若有金鑰再以 Anthropic 協定實跑一次起草確認不再 400；通過後 `CHANGELOG.md` 的 `[未發佈]` 變成 `[1.4.12]`，`app/build.gradle.kts` 版號同步，release workflow 成功並出現 APK | 維護者 | `CHANGELOG.md:9-20`；`app/build.gradle.kts:32-33`；`REVIEW.md` 未驗證段 |
| 分診上游 issue #86（Add AI/ML API as a preset for the reply and vision APIs）並推進水位 | Upstream check 2026-12-07 失敗：issue 軸在 #82 之後多了 #86，release 軸沒有新版（`Nothing to review`）、PR 軸沒有新項；這個 failure 是「有未審項目」，不是工具壞 | 在 `docs/DECISIONS.md` 記下 #86 的採用／不採用裁決與理由；`tools/upstream_baseline.json` 的 `reviewed_issue_through` 推進到 86；`python tools/check_upstream_updates.py --strict` exit 0，下一次排程的 Upstream check 轉綠 | Claude Sonnet | `gh run view 47825626925 --repo SanHsien/jev-chat-jarvis --log`；`docs/UPSTREAM.md` |

## 中期：等條件成立再做
| 項目 | 觸發條件 | 驗收方式 | 建議執行者 | 證據 |
| --- | --- | --- | --- | --- |
| 修上游 Android 程式的觀察清單項目（401／429 不重送、`InterruptedException` 不被吞、`parseThree` 容忍前文 `[笑]`） | 維護者決定本 fork 要修（每修一項 `docs/DIVERGENCE.md` 會多一列）或實機撞到金鑰錯／限流多打請求 | 對應單元測試（修前紅、修後綠）；`python tools/check_divergence.py` 通過；`gradlew :app:testDebugUnitTest :app:assembleDebug` 成功 | Claude Sonnet | 深掃報告觀察清單；`docs/DIVERGENCE.md` |
| 審上游 `c57ecc1`（v1.7）之後的新 release（或要採用的 commit），並把 `app/` 對映到上游 `cn/app/` 再比 | 上游發新 release，或維護者決定採用 baseline 之後的某個 commit（baseline 後上游 tip 目前領先 18 個 commit，本線 `track: release` 只看 release；issue／PR 軸的 failure 走近期表） | `docs/UPSTREAM.md` 新增當次審查一節；`tools/upstream_baseline.json` 的 `reviewed_through` 推進；`python tools/check_upstream_updates.py --strict` 綠 | Claude Sonnet | `tools/upstream_baseline.json`；`docs/UPSTREAM.md` 2026-10-25 一節；接續開發報告「刻意不做」 |
| LINE 群組聊天的測試案例 | 取得 LINE 群組畫面的真機 dump | `LineExtractorTest` 新增群組案例並通過；`docs/DECISIONS.md` 2026-09-25 群組一節的「未驗證」改為已驗證或更正 | 維護者（取得 dump）→ Claude Sonnet（寫測試） | `docs/DECISIONS.md:205-211` |
| 重新考慮 v1.7 的「換一組」、常駐卡片、回覆語言跟隨 | 維護者實際使用後覺得需要，或改變「半自動、不自動展開」的定案 | 先在 `docs/DECISIONS.md` 改定案並說明理由，再開工；實作後實機驗收 | 維護者 | `docs/UPSTREAM.md` 2026-10-25 一節 |

## 刻意不做
| 不做什麼 | 理由 | 什麼情況下重新考慮 |
| --- | --- | --- |
| 採用 WhatsApp／Soul／抖音支援與上游 `global/`、`feat/vision-judge` | 本 fork 範圍是 LINE＋X；`feat/vision-judge` 的區域設定與接口白名單衝突（`docs/UPSTREAM.md` #81 列） | 維護者要擴大支援的聊天軟體時 |
| 回貢上游 | 回貢須在當次對話取得維護者明確同意（`FORK.md:19`） | 維護者在當次對話明說要回貢某個修正 |
| 改寫歷史或與上游重新接上共同祖先 | `main` 是單一根 commit 屬已知事實（`FORK.md:4`），強推有 fork 風險 | 不重新考慮 |
| 為 Android 截圖／OCR 加本機自動化實機測試 | 本機測不到無障礙與截圖行為，只能實機驗收 | 有可用的 Android 模擬器／實機 CI 時 |

## 維護方式

上游每週一由 Upstream check 自動查（failure＝有未審項目，不是工具壞）；採用與否的判準與回來重看條件記在 `docs/UPSTREAM.md`。依賴更新由 Dependabot 與月度 Dependency freshness 處理，合併前看 ci 綠；發版依 `CHANGELOG.md` 版號規則（上游主.次.fork 序號）。
