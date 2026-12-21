# THIRD_PARTY_NOTICES（核對日期：2026-12-22）

本包只含文件、模板文字與測試結果 JSON，不含任何模型權重。以下為引用來源與授權邊界：

## 模型權重（不在本包內）

- Mistral 5 Nano Preview 權重：`mistralai/NemoChonk-Nano-95B-A7B-Preview`，Mistral 5 Ecosystem Open-Weight License（修改版 MIT；Model-as-a-Service 與年營收逾 10 億美元情境需另行授權）。完整授權以 HF repo 內 `LICENSE.md` 為準。
- Basalt 官方包：`jesdga/Mistral-5-Nano-Preview-Basalt` 內 `Mistral-5-Nano-Preview-MXFP4.basalt`（59.2 GB），SHA-256 `a4112e8130f4ac34979a4e3b41ef93327786e5cb85a8ccc64d8a25a653fcc200`（依官方包 README 記載）。
- Mac 測試權重：`dsif2012/NemoChonk-Nano-95B-A7B-Uncensored-oQ4e-mtp`（消融權重，58.47 GB）；其聊天模板為本包 v1 修改的起點（原始模板 SHA-256 `e7f66419f8075f348f368375c02e04c63b2e740fd8e58540e9c9a17459e207d5`，修改後 `cd734380cd45626761746c98da7d6619c9e2b4b5a2ad15f93d5029b77bf872bf`）。
- Basalt 破解版待測候選：`samurai-hps/NemoChonk-Nano-95B-A7B-Uncensored-MXFP4-Basalt`（OpenUncensored 消融權重重打包）、`L3Digital/NemoChonk-Nano-95B-A7B-Heretic-Basalt`。下載與使用前請核對各 repo 的授權聲明；本包不宣稱其授權狀態優於上游。

## 引擎

- Basalt 引擎（`jesdga95/basalt`）與 oMLX（`jundot/omlx`）為獨立專案，本包不收錄其程式碼；引用數字時標明來源與量測條件。
- GitHub issue／留言、Reddit／X 貼文不能一律假設受該 repo 程式碼授權涵蓋；本包僅摘要轉述並註明出處。

## 使用這份表的限制

- 來源層幫助選擇驗證方法，不表示每個條目都是上游缺陷。
- 沒有重跑全部 live 流程；歷史分數不等於現行保證。
- 新問題先歸類再補來源；不要因相似錯誤碼套用過去根因。
