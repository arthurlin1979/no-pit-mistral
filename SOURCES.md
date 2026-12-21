# SOURCES（核對日期：2026-12-22）

## 來源種類與證據強度

| 種類 | 內容 | 本包用法 |
|---|---|---|
| 本專案實測 | Mac oMLX 雙卷原始結果（`results/`）、速度探針、模板 A/B | 分數與速度的**唯一引用來源**，數字均重算自 JSON |
| 本次官方佐證 | Mistral 官方模型卡（AA v5.0.2 對照表）、Basalt 官方包 README 與 precision 文件 | 智力榜單與 Basalt 官方速度數字（標明外部來源、未本次重核） |
| 外部社群補充 | Reddit、X、mddb.cc 的對打與體感文 | 只作方向判讀，不作分數依據 |
| 待測（未收錄為結論） | Basalt 破解包（samurai-hps／Heretic）在 5096 的同場實測 | 僅記錄待測狀態，數字待補 |

## 官方佐證表

| 來源 | 適用條目 | 使用方式 |
|---|---|---|
| Mistral 5 Nano HF 模型卡（`mistralai/NemoChonk-Nano-95B-A7B-Preview`）AA Intelligence Index v5.0.2 表 | README 智力對照、MS-006 | 摘錄分數並標 effort（Nano 為 Max） |
| Basalt 官方包 README（`jesdga/Mistral-5-Nano-Preview-Basalt`）Speed／Quality 段 | Basalt 待測計畫、speed.md 外部數字 | 標明為官方包自測，未本次重核 |
| Basalt precision 文件（`docs/precision/mistral5.md`，repo 連結） | THIRD_PARTY_NOTICES 的品質數字 | 僅連結，不宣稱已重跑 |

## 收錄原則（尚未核實與未收錄）

- Basalt 破解包在 5096 的實測：撰寫時下載中，**未收錄為結論**；完成後補進 records 與 speed.md。
- 社群體感（巨觀感受）只收錄可回溯的公開文（Reddit／X 搜尋索引片段），登入牆後無法完整讀取的內文不引述細節。
- 權重檔本身不入 repo；模板 diff 以 `v1/v1_vs_native.diff` 留存。

## 使用這份表的限制

- 來源層幫助選擇驗證方法，不表示每個條目都是上游缺陷。
- 沒有重跑全部 live 流程；歷史分數不等於現行保證。
- 新問題先歸類再補來源；不要因相似錯誤碼套用過去根因。
