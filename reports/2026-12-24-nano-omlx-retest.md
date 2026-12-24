# Mistral 5 Nano (NemoChonk 95B-A7B) Mac oMLX 重測（2026-12-24）

問題：12-22 在 Mac oMLX 測過之後，它有沒有因為模板優化或 oMLX 升級而變聰明、變快？

## 結論

- **沒有可量測的變聰明**：同套困難卷 v1.3 重測為 **87/100**（ability 72/84、code 10/11、speed 5/5，code 為補畫面映像後重跑的正確分數），對照 12-22 優化模板首跑 89/100（74/84、10/11、5/5），差 -2 在 temp 1.0 的 ±2 抖動內（12-22 報告原有註記）。
- **速度探針變快、全卷牆鐘反而變慢**：探針 prefill 15K/62K 為 1,563／1,964 tok/s（12-22：830–882），decode 串流探測 96.5 tok/s（12-22 逐題中位數約 57）；但全卷 runner 總牆鐘 771 秒，慢於 12-22 優化版的 529 秒（prompt/completion 量相近）。探針與全卷口徑不同（快取/排程），全卷數字僅供參考，不宣稱整體加速。
- 判讀：12-22 的模板紀律注入已把這顆在 oMLX 上的主要弱點（多步工具鏈 turn-limit）修掉，今天沒有進一步的智力變化；oMLX 0.8.8（12-23 升級）對 mistral_large5 路徑的影響未見於本輪分數。

## 條件

- 機器：Mac Studio M3 Ultra 512GB，oMLX 0.8.8（12-22 測時為 0.8.7）。
- 模型：`NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp`（`~/.omlx/models/dsif2012/`），設定 `max_context_window=524288`、`mtp_enabled=true`、`specprefill_enabled=false`（與 12-22 相同）。
- 模板：12-22 優化版（原生外殼＋6 條工具紀律注入）仍在（`chat_template.jinja` 5,717 bytes，未被 0.8.8 升級覆蓋；模型目錄不在 App bundle 內）。
- 題卷與參數：困難卷 v1.3（paper/runner），temp 1.0、top_p 0.95、top_k 20、seed 42、reasoning_effort low，與 12-22 同。
- 速度探針：數學題、工具呼叫、1024-token decode（串流）、15K/62K prefill（串流 TTFT）。

## 速度探針（2026-12-24）

- 數學 12345×6789：正確，generation 61.4 tok/s（首次載入含 model_load 13.8s）。
- 工具呼叫 get_weather：參數正確，0.7s（熱載入後）。
- Decode 串流 1024 tokens：96.5 tok/s（12-22 逐題中位數約 57、短題峰值 100）。
- Prefill 15K：1,563 tok/s（16,024 tokens，TTFT 10.3s）；62K：1,964 tok/s（66,144 tokens，TTFT 33.7s）。12-22 同位置探針為 831–882 tok/s。

## 困難卷 v1.3 分組

- ability：72/84（2026-12-22 優化版 74/84）。敗題：R2T-09、R3L-01、R4T-04、R4T-05、TOL-012、R7F-01、R8T-06、HMATH-010、R2L-05、IMG-006、R3T-02、R9I-01。
- code：10/11（敗 R2C-02，與 12-22 優化版相同）。
- speed：5/5。
- 合計 **87/100**（12-22 優化版主跑 89/100；合併最佳 90/100，本輪為單次主跑口徑）。

## 判分環境事故（已排除，非模型因素）

第一次全卷跑完為 77/100，但 code 11 題全敗、error 皆為 `Candidate rejected or failed`。查證：判分映像 `node:24.18.0-bookworm` 已不在本機 Docker（12-22 時存在），gradeCode 無法執行程式判分。拉回映像後只重跑 code 11 題子集：**10/11 PASS**（僅 R2C-02 敗），與上表 code 分數一致。教訓：重跑基準前先確認 `grade-code` 映像在位，否則 code 分數全滅會偽裝成模型退步。

## 對照基線

| 條件 | 困難卷 v1.3 |
|---|---:|
| 12-22 原生模板 (oMLX 0.8.7) | 71/100 |
| 12-22 紀律模板 (oMLX 0.8.7) | 89/100 |
| 2026-12-24 紀律模板 (oMLX 0.8.8) | **87/100** |

結果原始檔：`bench/LLM-Test-100-v2hard/results/run-20261224-nano-omlx-v13.json`（code 修正前原始分數 77，含誤殺）、`run-20261224-nano-omlx-v13-code11.json`（code 子集重跑）。
