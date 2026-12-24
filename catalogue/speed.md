# speed（核對日期：2026-12-24）

數字全部來自本包 `results/` 的 JSON 重算、2026-12-22 的 Mac 探針與 2026-12-24 的 oMLX 0.8.8 重測探針；公式：平均 tok/s = completion_tokens ÷ (total_ms/1000)（runner 摘要），中位數為逐題 `tokens_per_sec` 中位數。快取 caveat 見文末。

## 本機探針（Mac M3 Ultra, oMLX 0.8.7, Nano oQ4e, 冷前綴、非串流）

| 項目 | 實測 |
|---|---|
| prefill 15K（prompt 13,436） | 862 tok/s（TTFT 15.58 s） |
| prefill 31K（prompt 26,835） | 882 tok/s（TTFT 30.43 s） |
| prefill 62K（prompt 53,635） | 831 tok/s（TTFT 64.55 s） |
| decode（短題／工具） | 100／68 tok/s（generation 欄位） |
| decode 長文（1024 tokens） | 57.2 tok/s |

同機對照：Qwen3.8 Flash-Next 冷 prefill 約 1,330 tok/s、decode 約 79–87 tok/s（2026-12-14 A/B，當時記載）。

## Mac oMLX 重測（2026-12-24, oMLX 0.8.8, 同紀律模板）

| 項目 | 實測 |
|---|---|
| prefill 15K（prompt 16,024） | 1,563 tok/s（TTFT 10.3 s，串流） |
| prefill 62K（prompt 66,144） | 1,964 tok/s（TTFT 33.7 s，串流） |
| decode 串流探測（1024 tokens） | 96.5 tok/s |
| 困難卷 v1.3 模板版重測 | **87/100**（ability 72/84、code 10/11、speed 5/5；總時間 771.1 s、prompt 520,745、completion 27,981、平均 36.29 tok/s、逐題中位數 48.8 tok/s） |

與 12-22 模板版（89/100、528.7 s）差 2 題屬單跑抖動；探針變快但全卷牆鐘較慢，口徑不同（探針為同前綴串流、全卷含逐題成本與判分），不可直接相減。code 首跑 0/11 為判分映像缺失誤殺，補拉映像後子集重跑 10/11（見 MS-012）。原始 JSON 見 `results/mac-omlx-v13-tpl-20261224.json` 與 `results/mac-omlx-v13-tpl-code11-20261224.json`。

## Runner 摘要重算（Mac oMLX，pass@1）

| 執行 | 分數 | 總時間 | prompt tokens | completion | 平均 tok/s | 逐題中位數 tok/s |
|---|---|---:|---:|---:|---:|---:|
| 簡單卷 原生 | 100/105 | 1,058.6 s | 470,245 | 16,705 | 15.78 | 58.6 |
| 簡單卷 模板 v1 | 99/105 | 261.0 s | 478,020 | 18,292 | 70.08 | 69.8 |
| 簡單卷 模板重測子集 | 2/6＋speed 5/5 | 39.4 s | 456,192 | 2,215 | 56.28 | 80.3 |
| 困難卷 原生 | 71/100 | 415.0 s | 470,169 | 22,483 | 54.18 | 56.6 |
| 困難卷 模板 v1 | 89/100 | 528.7 s | 522,325 | 25,537 | 48.30 | 49.8 |
| 困難卷 模板子集 | 16/20＋speed 5/5 | 91.4 s | 496,254 | 4,017 | 43.97 | 57.9 |
| 困難卷 模板重測子集 | 1/11＋speed 5/5 | 103.6 s | 453,816 | 6,527 | 62.98 | 80.9 |

Caveat（必讀）：模板版與重測的總時間受 prefix cache 污染（同題子集與 speed 標準 prompt 在同晚先後重跑），不可與原生冷跑直接比「加速比」；逐題中位數 tok/s 同樣偏高。冷啟動基準以原生首跑與探針為準。

## Basalt 同場實測（5096, RTX 5090, samurai-hps 破解包, 2026-12-22）

| 項目 | 原生模板 | ＋紀律模板（引擎 patch） |
|---|---|---|
| 簡單卷 v0.1（總時間／平均 tok/s） | 100/105，172.9 s，127.86 | 未跑（Mac 經驗預期持平 ±2） |
| 困難卷 v1.3（總時間／平均 tok/s） | 70/100，178.0 s，98.99 | **86/100**，224.8 s，98.55 |
| prefill 62K 探針（總時間） | 5.12 s | 5.10 s |
| decode 1024 tokens 探針 | 4.29 s | 4.35 s |

逐題中位數 tok/s：原生簡單 141.8、困難 139.3；模板後困難 119.8。Caveat：runner 平均 tok/s = completion ÷ 總時間（含 prefill），與探針 generation 速率口徑不同；模板只讓工具題 prompt 多約 170 tokens。

## 外部速度（非本機實測，僅供方向判讀）

- Basalt 官方包（RTX 5090, basalt-bench, kv int8, 單請求）：decode MTP on 283（對話）／447（結構化）／268（散文）tok/s，MTP off 約 203；prefill 11,620 tok/s @16K、11,956 @64K。5090＋5060 Ti peer：302／435／302。
- API（Artificial Analysis 當前頁面）：Nano (Max) 316 tok/s、首答案 24.94 s、7.2 分鐘/題、137K output tokens/題；Qwen3.8-Flash-Next 94 tok/s、首答案 63.47 s。兩者皆為託管 API 且 effort／工作負載不同，不與本機數字相減。

## 使用這份表的限制

- 來源層幫助選擇驗證方法，不表示每個條目都是上游缺陷。
- 沒有重跑全部 live 流程；歷史分數不等於現行保證。
- 新問題先歸類再補來源；不要因相似錯誤碼套用過去根因。
