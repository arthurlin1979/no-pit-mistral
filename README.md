# no-pit-mistral：Mistral 5 Nano 在本機的實測、模板與避坑紀錄

核對日期：2026-12-24｜[English](README.en.md)

一句話定位：Mistral 5 Nano（NemoChonk 95B-A7B）能不能在本機當主力？這包把我們在 Mac oMLX 上的雙卷實測、紀律模板 A/B、速度探針與 Basalt 路線研究整理成可重現的文件。

![封面：戴著聖誕小帽的巴丹鸚鵡](assets/cover.jpg)

獨立聲明：本專案與 Mistral AI、NVIDIA、Basalt 專案無隸屬關係；模型權重不在本包內（授權見下）。部分內容由 AI 協助搜尋及編輯，不宣稱所有方法皆由我們發明。

## 為什麼有這個專案

老實講，Mistral 5 Nano 這支模型有點尷尬：官方榜單智力分數比 Qwen3.8-Flash-Next 高（AA Index 35.6 對 28.2），網友體感也說它寫程式不錯，可是我們在 Mac 上第一次跑完 100 題，困難卷只有 71 分——不是它笨，是它會不斷呼叫工具、不收尾。後來發現不用換外殼、只加六條紀律規則，分數就跳到 89 分。這包就是把「什麼真的有用、什麼是幻象」留下紀錄：榜單分數、不同硬體的速度、模板改法、Basalt 破解包來源，全部寫清楚，也寫明每一塊的證據邊界。

## 先從這裡讀

- [QUICKSTART.md](QUICKSTART.md)：Mac oMLX 載入、設定與跑測最小步驟。
- [v1/RELEASE.md](v1/RELEASE.md)：紀律模板 v1 的由來、改法與 A/B 數字（中文自述）。
- [reports/2026-12-24-nano-omlx-retest.md](reports/2026-12-24-nano-omlx-retest.md)：2026-12-24 oMLX 0.8.8 重測（困難卷 87/100）與判分映像事故。
- [catalogue/speed.md](catalogue/speed.md)：速度總表（探針＋runner 實測，含快取 caveat）。
- [PITFALLS.md](PITFALLS.md)：最容易誤判的地方速查（MS-001 起）。
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md)：照症狀找問題。
- [BLOCKS.md](BLOCKS.md)：我們改了什麼、哪些不予收錄。
- [catalogue/INDEX.md](catalogue/INDEX.md)：紀錄編號索引。
- [SOURCES.md](SOURCES.md)：來源分類與證據強度。
- [NOTICE](NOTICE)：上游與修改清單。

## 最小操作方式

1. 下載權重（本包不含權重）：Mac oMLX 用 `dsif2012/NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp`（58.47 GB）；Basalt 路線待測包見 SOURCES。
2. 套用設定：`max_context_window=524288`、MTP depth 3、SpecPrefill 關（細節見 QUICKSTART）。
3. 套用模板：使用 `v1/chat_template.jinja` 覆寫模型目錄的模板來源（oMLX 為 `tokenizer_config.json` 的 `chat_template` key，同步 `.jinja` 檔），改前先備份原版。
4. 跑測：使用同系列的 [no-pit-llm-test-100](https://github.com/arthurlin1979/no-pit-llm-test-100) runner（v0.1 簡單卷／v1.3 困難卷）。

## 核心表格：實測成績（2026-12-21 夜間，Mac M3 Ultra，oMLX）

| 卷 | 原生模板 | ＋紀律模板 v1 | ＋模板合併最佳（重測） |
|---|---:|---:|---:|
| 簡單卷 v0.1（105 題） | 100 | 99 | 101 |
| 困難卷 v1.3（100 題） | 71 | **89** | 90 |

困難卷 ability 57/84 → 74/84、code 9/11 → 10/11；逐題對照翻盤 18、退步 0（單次口徑）。速度：冷 prefill 約 850 tok/s、decode 中位數約 57 tok/s——在這台 Mac 上慢於同機 Qwen（prefill 約 1,330 tok/s）；2026-12-24 以同模板於 oMLX 0.8.8 重測困難卷為 **87/100**（ability 72/84、code 10/11、speed 5/5），與 12-22 模板版 89 差 2 題屬單跑抖動，探針 prefill 15K/62K 升至 1,563/1,964 tok/s、decode 串流 96.5 tok/s（全卷牆鐘 771 秒與探針口徑不同，見 `catalogue/speed.md`）。

Basalt 路線（5096, RTX 5090, samurai-hps 破解包, 2026-12-22 實測）：原生模板簡單 100、困難 70；同一紀律規則改以**引擎 renderer patch** 注入（pack 區段會被忽略，見 PITFALLS MS-011）後困難卷 **86/100**（翻盤 17、退步 1），速度與原生相同（prefill 62K 約 5.1 秒、decode 約 240 tok/s）。細節見 `catalogue/speed.md` 與 OB 報告 `2026-12-22-nano-basalt-100test.md`。

對照組（同套考卷，見 no-pit-llm-test-100）：Qwen DQ8＋v9 簡單 104／困難 94（合併最佳）、Muse Ember 簡單 102／困難 71。

## 已知限制

- Mac oMLX 路徑是新引擎路徑，prefill 慢於 Qwen 同機表現；不要把 M5 Ultra 或 Basalt 官方數字套用到 M3 Ultra。
- 模板只注入於有 tools 的請求；純文字行為與原生相同。答案錯類失敗（知識／推理）模板無法修。
- 單跑 pass@1 有 temp 抖動（約 ±2 題）；合併最佳帶樂觀偏差，正式能力以單次主跑為準。
- Basalt 路線已於 2026-12-22 在 5096 實測入庫（見上方 Basalt 段落）；5096 上的 Nano 包已於 2026-12-24 備份至備份機後自 5096 刪除，需要時拷回即可。

## 使用這份表的限制

- 來源層幫助選擇驗證方法，不表示每個條目都是上游缺陷。
- 沒有重跑全部 live 流程；歷史分數不等於現行保證。
- 新問題先歸類再補來源；不要因相似錯誤碼套用過去根因。

## 授權

本包文件與模板程式採 MIT（見 [LICENSE](LICENSE)）。模型權重不在本包內：Mistral 5 Nano 權重適用 Mistral 5 Ecosystem Open-Weight License（第三方修改版 MIT，營收逾 10 億美元等情境需另行授權），Basalt 破解包為第三方消融權重的重新打包，授權與責任邊界見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 與 [SOURCES.md](SOURCES.md)。

## 範圍與維護

- 本包只記錄 Mistral 5 Nano 在本工作環境的實測與模板工作；引擎本身（Basalt／oMLX）與權重發行不在範圍內。
- 歷史數據是當時紀錄，未隨上游更新重跑；引用分數時請保留時點與條件。
- 同系列：[no-pit-qwen38](https://github.com/arthurlin1979/no-pit-qwen38)（Qwen 模板工程）、[no-pit-llm-test-100](https://github.com/arthurlin1979/no-pit-llm-test-100)（考卷與判分）。

最後更新：2026-12-24
