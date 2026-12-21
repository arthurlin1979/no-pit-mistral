# AGENTS.md（核對日期：2026-12-22）

給 AI 的入口。先按順序讀，再動手。

1. 先讀 [README.md](README.md) 的核心表格與「已知限制」，再讀 [v1/RELEASE.md](v1/RELEASE.md)；數字一律以 `catalogue/speed.md` 與原始 results JSON 為準，不憑記憶改寫。
2. 開工前先核對目標機器的引擎與模板來源：oMLX 讀 `tokenizer_config.json` 的 `chat_template` key（`.jinja` 檔僅供對照），Basalt 讀 pack 內建格式；改模板前先備份原版到 `.bak-YYYYMMDD-orig`。
3. 改模板只許動「規則注入層」：保留原生外殼（`[THINK]`、`[TOOL_CALLS]`、`[MODEL_SETTINGS]`），不得移植其他模型的格式外殼；驗證順序固定為渲染測試 → 單題 smoke → 失敗子集 A/B → 全卷。
4. 比速度必須同機、同引擎、同 effort、同冷熱狀態，並標註晶片與量化；跨硬體數字不可直接相減，prefix cache 吃到的重測時間不可與冷跑相比。
5. 引用分數須帶時點與條件（日期、引擎、effort、單跑或合併最佳）；合併最佳帶樂觀偏差，正式能力以單次主跑為準。
6. 不記錄、不提交：API key、token、私人路徑、客戶資料、完整對話紀錄；權重檔不入 repo。
7. 新坑先寫進 `PITFALLS.md`（MS- 編號續編），再決定是否同步 `catalogue/records.md`；負面結果（未翻盤、退步）也要留。

範圍與授權見 [README.md](README.md)「授權」與 [NOTICE](NOTICE)。

## 使用這份表的限制

- 來源層幫助選擇驗證方法，不表示每個條目都是上游缺陷。
- 沒有重跑全部 live 流程；歷史分數不等於現行保證。
- 新問題先歸類再補來源；不要因相似錯誤碼套用過去根因。
