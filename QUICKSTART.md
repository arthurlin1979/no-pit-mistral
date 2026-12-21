# QUICKSTART（核對日期：2026-12-22）

Mac oMLX 路徑最小步驟（本包實測環境：M3 Ultra 512GB、oMLX 0.8.7）。Basalt 路徑見下方「Basalt 路線（待測）」。

## 1. 準備權重（58.47 GB，本包不含）

```bash
hf download dsif2012/NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp \
  --local-dir ~/.omlx/models/dsif2012/NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp
```

大檔下載完先核對 12 個 shards 齊全再下一步（`ls *.safetensors | wc -l` 應為 12）。

## 2. 註冊模型

oMLX 不會自動掃到新資料夾。用 admin API 觸發重新探索：

```bash
curl -X POST -H "Authorization: Bearer <oMLX API key>" http://127.0.0.1:8000/admin/api/reload
```

注意：reload 會卸載未釘選的已載入模型（例如 Qwen），測完記得載回。

## 3. 套用模型設定

```bash
curl -X PUT -H "Authorization: Bearer <oMLX API key>" -H 'Content-Type: application/json' \
  -d '{"max_context_window":524288,"mtp_enabled":true,"mtp_adaptive_max_depth":3,"specprefill_enabled":false}' \
  http://127.0.0.1:8000/admin/api/models/NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp/settings
```

`specprefill_enabled=false` 是刻意的：Qwen 的 draft 模型與 Mistral tokenizer 不相容，會靜默失效（見 PITFALLS MS-002 的模板來源條目與 BLOCKS B2）。

## 4. 套用模板（紀律模板 v1）

先備份，再把 `v1/chat_template.jinja` 寫入模型目錄的兩處來源：

1. `tokenizer_config.json` 的 `chat_template` key（oMLX 實際讀取處）。
2. 同步覆寫 `chat_template.jinja` 檔（保持兩份一致，避免其他工具讀到舊版）。

改完先做渲染與單題 smoke（數學題＋工具呼叫各一發），確認 `[TOOL_CALLS]` 仍能被解析，再跑測試。

## 5. 載入與探針

```bash
curl -X POST -H "Authorization: Bearer <oMLX API key>" \
  http://127.0.0.1:8000/admin/api/models/NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp/load
```

速度探針以非串流請求量 `prompt_tokens_per_second`／`generation_tokens_per_second`（usage 欄位）；prefill 探針用隨機鹽前綴的唯一 prompt 冷測，並確認 `cached_tokens=0`。

## 6. 跑雙卷

使用同系列 [no-pit-llm-test-100](https://github.com/arthurlin1979/no-pit-llm-test-100) 的 runner（金鑰只放 `BENCH_API_KEY`，不要寫進檔案）。失敗題重測用 `ONLY_IDS` 子集模式；合併最佳口徑與 caveat 見 `catalogue/speed.md`。

## Basalt 路線（待測，數字為官方包 README）

- 官方包：`jesdga/Mistral-5-Nano-Preview-Basalt` 的 `Mistral-5-Nano-Preview-MXFP4.basalt`（59.2 GB），需 Basalt ≥0.9.0。
- 破解（消融）包：`samurai-hps/NemoChonk-Nano-95B-A7B-Uncensored-MXFP4-Basalt`、`L3Digital/NemoChonk-Nano-95B-A7B-Heretic-Basalt`（見 SOURCES）。
- 啟動範例：`basalt serve <pack.basalt> --vision dynamic`，context 依部署需求設定（本工作區對齊 512K）。
- 本包撰寫時 Basalt 包尚在下載／待測階段，未寫入實測分數；有結果後補進 `catalogue/speed.md` 與 records。

## 使用這份表的限制

- 來源層幫助選擇驗證方法，不表示每個條目都是上游缺陷。
- 沒有重跑全部 live 流程；歷史分數不等於現行保證。
- 新問題先歸類再補來源；不要因相似錯誤碼套用過去根因。
