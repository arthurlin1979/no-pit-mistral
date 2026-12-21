# BLOCKS（核對日期：2026-12-22）

只列本專案對上游模板／設定的修改；上游原生內容不列。每項含實證證據與狀態。

## B1 紀律規則注入（discipline injection）— 有效

- 說明：保留 Mistral 原生外殼（`[SYSTEM_PROMPT]`、`[MODEL_SETTINGS]`、`[THINK]`、`[TOOL_CALLS]`），僅在請求帶 tools 時，於 system 區注入 6 條工具紀律規則（一次一工具、參數逐字照抄、只用列出的工具與參數名、工具呼叫只用原生格式、缺值先問、結果足夠即回答）。無 system 訊息時自動補一個 system 區塊；無 tools 時不注入。
  - English term: discipline-rule injection inside the native shell.
- 實證：困難卷 71/100 → 89/100（ability 57→74、code 9→10），逐題翻盤 18、退步 0；子集 20 題全滅 → 16/20 通過。簡單卷 100 → 99（−1 抖動）。詳見 `v1/RELEASE.md`。
- 狀態：**有效**（現行 v1）。

## B2 SpecPrefill 關閉（SpecPrefill off）— 有效（刪減）

- 說明：Nano 模型設定將 `specprefill_enabled` 設為 false。Mistral tokenizer（n4-v6）與 Qwen draft 模型不相容，開啟只會靜默失效或白燒算力。
  - English term: disable incompatible speculative prefill.
- 實證：Qwen 同機經驗為「無 draft 時靜默 no-op、不寫 log」；Nano 直接關閉避免假啟用。
- 狀態：**有效（刪減）**。

## B3 Context 對齊 512K（context alignment）— 有效

- 說明：`max_context_window=524288`，與艦隊 Qwen 部署（5092／5094／5096）對齊，方便同條件 A/B；模型原生上限 1,048,576 未全開。
  - English term: context-window alignment.
- 實證：雙卷 speed 題（最高 192K prompt）全過；設定經 admin API 寫入並驗證。
- 狀態：**有效**。

## 不予收錄

- **移植 Qwen 式 ChatML 外殼**：試圖以他家格式取代原生 `[THINK]`／`[TOOL_CALLS]` 外殼會破壞模型後訓練格式與引擎解析，未採用；紀律規則必須留在原生外殼內（造成有害結果，故不收錄）。
- **以模板修答案錯類題目**：知識／推理錯誤（如 HMATH-010）不在模板能力範圍，不以改模板宣稱修復，僅記錄於 records。

## 使用這份表的限制

- 來源層幫助選擇驗證方法，不表示每個條目都是上游缺陷。
- 沒有重跑全部 live 流程；歷史分數不等於現行保證。
- 新問題先歸類再補來源；不要因相似錯誤碼套用過去根因。
