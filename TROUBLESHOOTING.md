# TROUBLESHOOTING（核對日期：2026-12-22）

照症狀找。每條給「先查什麼 → 對應坑（MS-）」。

## 模型回答了，但工具題一直失敗（turn-limit）

- 先確認模板是否已套用紀律規則（有 tools 的請求才注入；純文字對話本來就不注入）。→ MS-003
- 看單題 turns 數與 completion_tokens：9 輪燒滿多半是「不收尾」而非不會做。→ `catalogue/records.md` MR-003

## 工具參數被判 bad-args

- 先看原始 arguments JSON 與 mock 期望逐字比對（鍵名、空格、數值格式）。→ MS-004

## 改了模板卻沒有效果

- oMLX 讀的是 `tokenizer_config.json` 的 `chat_template` key；只改 `.jinja` 檔不會生效，兩處要同步，並確認模型已重新載入。→ MS-002
- 若症狀是格式整個壞掉（工具不被解析、推理外露），優先懷疑外殼被改過，回復原版備份再查。→ MS-001

## 速度和別人差好幾倍

- 先標三件事再比：晶片、引擎、量化；再查 effort 與 prefix cache（`cached_tokens`）。→ MS-005、MS-006、MS-009
- Mac 上 prefill 特別慢時，確認 SpecPrefill 是關閉狀態（開著但 draft 不相容只會白燒時間）。→ BLOCKS B2

## 良性請求被拒絕

- 先分「權重後訓練拒答」與「提示詞觸發拒答」：官方權重在 effort low／high 拒答數幾乎相同，提示詞調整只能部分改善。→ MS-007
- 需要無拒答的自用部署時，改用消融權重包（Basalt 見 SOURCES；oMLX 見 dsif2012 包），並核對來源與授權。→ MS-008

## Basalt 包找不到／版本不合

- 官方包需要 Basalt ≥0.9.0；先核對 `basalt --version` 與包的 sha256（見 THIRD_PARTY_NOTICES）。→ MS-008
- 單卡跑不動先查 RAM：專家有一部分放系統 RAM，RAM 不足會退化或失敗。→ SOURCES 的 Basalt 包條目

## 使用這份表的限制

- 來源層幫助選擇驗證方法，不表示每個條目都是上游缺陷。
- 沒有重跑全部 live 流程；歷史分數不等於現行保證。
- 新問題先歸類再補來源；不要因相似錯誤碼套用過去根因。
