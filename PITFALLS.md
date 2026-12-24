# 坑速查（核對日期：2026-12-24）

| ID | 主題／來源層 | 容易誤判的地方 | 建議處理與驗證 |
|---|---|---|---|
| MS-001 | 模板外殼；本專案 | 以為把 Qwen 式模板整份搬過來就能用 | 保留原生外殼（`[THINK]`、`[TOOL_CALLS]`、`[MODEL_SETTINGS]`），規則只加在 system 區；驗：改版後先跑單題工具 smoke，確認 `tool_calls` 仍被解析 |
| MS-002 | 模板讀取來源；本專案／oMLX 經驗 | 只改 `chat_template.jinja` 就以為生效 | oMLX 實際讀 `tokenizer_config.json` 的 `chat_template` key，兩處同步覆寫並備份原版（`.bak-YYYYMMDD-orig`）；驗：改版後載入模型並以工具題確認規則是否注入（prompt_tokens 應增加約 160） |
| MS-003 | turn-limit；本專案 | 9 輪燒滿就判定模型不會做工具題 | 先分類失敗：turn-limit 多半是收尾紀律問題；加「一次一工具、結果足夠即回答」規則後子集 15/15 翻盤（見 records MR-003）；驗：子集 A/B 再跑全卷看退步數 |
| MS-004 | bad-args；本專案 | 把參數錯誤歸因於模型智力 | 逐字比對 arguments 與期望鍵名／值格式；「逐字照抄」規則只翻盤 1/4（R8T-07），其餘屬硬題；驗：保留原始 arguments 樣本再下結論 |
| MS-005 | 跨硬體速度；外部＋本專案 | 拿 M5 Ultra 的 5,841 tok/s 預期 M3 Ultra 也一樣快 | 比速度前先標晶片、引擎、量化、effort；同機實測 M3 Ultra 冷 prefill 約 850 tok/s；驗：數字一律附量測條件（見 `catalogue/speed.md`） |
| MS-006 | effort 決定輸出量；外部（AA）＋本專案 | 把不同 effort 的 tok/s 與分數直接相減 | Max 與 low 的每題 token 數可差 10–100 倍；AA v5.0.2 的 Nano 35.6 是 Max 成績；驗：引用分數必標 effort 與日期 |
| MS-007 | 拒答與權重；外部（OpenUncensored） | 以為調 prompt 或降 effort 就能解拒答 | 官方權重在 low／high 拒答數接近（98／99）；提示詞只能部分改善；驗：以良性請求集計拒答次數再決定是否換消融權重 |
| MS-008 | Basalt 包來源；外部（HF） | 以為 jesdga 官方包就是破解版，或隨便抓同名包 | 官方包是原版權重；破解版（samurai-hps、Heretic）為第三方消融重打包，下載前核對 repo、檔案大小與 sha256，授權仍屬 Mistral Ecosystem；驗：記錄來源與雜湊後再測 |
| MS-009 | 快取假象；本專案 | 重測總時間暴降就宣稱加速 | 重測會吃 prefix cache（speed 題與同題重跑最明顯）；驗：查 `cached_tokens` 與分開標冷／熱，總時間不可跨批次直接比 |
| MS-010 | 模板注入範圍；本專案設計 | 以為規則注入會改變純文字行為 | v1 只在有 tools 的請求注入，純文字路徑與原生模板逐字相同；驗：三情境渲染測試（無 system＋tools、有 system＋tools、無 tools） |

| MS-011 | Basalt 模板來源；本專案（5096 實測） | 以為在 `.basalt` pack 尾端追加 `tokenizer/chat_template.jinja` 區段就能換模板 | mistral5 的模板是引擎 renderer 硬編碼（`uses_template_source=False`），pack 區段被忽略（工具題 prompt 不變是驗證訊號）；要加規則只能 patch `serve/models/mistral5.py` 的 renderer 並在 system 區注入，先備份再改；驗：工具題 prompt_tokens 應增加約 170、純文字題不變（34 保持） |
| MS-012 | 判分環境；本專案（2026-12-24 重測） | 程式題 11 題全敗就判定模型退步 | 症狀：error 皆為 `Candidate rejected or failed`——grade-code 需要本機既有映像 `node:24.18.0-bookworm`（不自動 pull），缺映像時 11 題全自動敗；先 `docker pull` 補映像再用 ONLY_IDS 只重跑 code 子集（2026-12-24 實測 10/11 通過即證環境問題）；驗：重跑前先 `docker image inspect node:24.18.0-bookworm` |

## 使用這份表的限制

- 來源層幫助選擇驗證方法，不表示每個條目都是上游缺陷。
- 沒有重跑全部 live 流程；歷史分數不等於現行保證。
- 新問題先歸類再補來源；不要因相似錯誤碼套用過去根因。
