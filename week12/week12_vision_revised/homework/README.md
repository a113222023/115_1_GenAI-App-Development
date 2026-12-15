# 第12週回家作業：一張自己的圖（收據抽取）

## 任務
- 選擇的任務：**收據抽取**，固定欄位：merchant、date、total、visible_text、warnings
- 圖片：自製虛構收據，用 Python（Pillow）產生，沒有個資，也不是真實店家
  - `my_receipt.png`：正常（有日期與總額）
  - `my_receipt_no_date.png`：資訊不足（拿掉第2行日期）
  - `broken.png`：錯誤測試用，副檔名是 .png，內容其實是純文字

## 版本
| 項目 | 版本 |
|---|---|
| 模型 | gpt-5.4-mini |
| detail | auto |
| Python | 3.13.5 |
| Streamlit | 1.63.0 |
| openai | 2.49.0 |
| App | `student/app.py`，和 Notebook 使用同一個 `build_image_content`（A） |

## 啟動方式
在 `week12_vision_revised` 資料夾執行：

1. 安裝套件：`python -m pip install -r requirements.txt`
2. 建立 `.env`，寫入 `OPENAI_API_KEY=你的金鑰`（已列入 `.gitignore`，不上傳）
3. 啟動 App：`python -m streamlit run student/app.py`
4. 預設 0 次 API，只顯示預覽與 content；勾選「啟用真實API」後，每次提交 1 次 Responses

## 作業紀錄

| 圖片／任務／問題 | 模式 | 原圖上的證據（先自己看） | 模型結果 | 判斷 | 如何修正與重測 |
|---|---|---|---|---|---|
| my_receipt.png／抽取（正常） | 自己的API（gpt-5.4-mini，detail=auto） | merchant「SUNNY BOOKSHOP - HOMEWORK DEMO」（第1行）；date「Date: 2026-12-03」（第2行）；total「TOTAL TWD 250」（第7行）。已人工核對，品項45＋40＋130＋35＝250 | merchant、date、total＝250全對；visible_text 8行，和原圖一致；格式通過檢查。usage：input 1267／output 180 | 正確 | 不需修正 |
| my_receipt_no_date.png／抽取（資訊不足） | 自己的API（gpt-5.4-mini，detail=auto） | 沒有日期那一行（第2行空白）；merchant在第1行；total「TOTAL TWD 250」在第7行 | merchant正確；date＝null，warnings寫「圖片中未見日期欄位或日期文字，無法確認日期」；total＝250正確；visible_text 7行，和原圖一致；格式通過檢查。usage：input 1267／output 158 | 合理看不到（date）；merchant、total正確 | 不需修正；沒有編造日期 |

**10-1 讀回**：兩份紀錄都和原圖比對過 SHA-256，結果一致。

| 紀錄 | 原圖 | original_sha256 |
|---|---|---|
| `record_normal.json` | `my_receipt.png` | `1d568edcdb2b26aa28026022513364ff3fda49945ca6aa8445d2e44ae16747e5` |
| `record_no_date.json` | `my_receipt_no_date.png` | `a056e8b5602b4356bc1a5488aab86e5ab36c73f01115efb393613a51e0614322` |

**人工核對**：總額 250 在原圖第7行「TOTAL TWD 250」；日期 2026-12-03 在原圖第2行。
「格式通過」只代表欄位與型別正確，內容是另外回看原圖逐欄核對的。

## 錯誤／邊界紀錄：上傳損壞的圖片

| 項目 | 內容 |
|---|---|
| 情境 | 上傳 `broken.png`：副檔名是 .png，內容其實是純文字，不是圖片 |
| 預期 | App 在本機檢查圖片時就擋下來，顯示錯誤訊息，不送出 API 請求 |
| 實際 | 顯示「圖片損壞或無法完整解碼」，沒有產生 content，也沒有回答；測試時未勾選真實API，0 次請求 |
| 處理 | 不修補損壞的檔案，改上傳格式正確的 `my_receipt.png`；送出前先預覽，確認圖片能被解碼 |
| 重測 | 改上傳 `my_receipt.png`，在預設模式（0 次 API）重新提交，正常顯示 PNG 預覽與 content；畫面上沒有留下舊的錯誤或答案 |

## 請求次數
| 項目 | 次數 |
|---|---|
| 課堂 B 必做（7題） | 7 |
| 課堂 detail 選做（high） | 1 |
| 回家作業：正常＋資訊不足 | 2 |
| 錯誤測試（broken.png，未勾真實API） | 0 |
| **合計** | **10** |

註：下載資料夾中的 `vision_record (11).json` 和 `(10)` 內容完全相同，是重複下載，不是新請求，所以沒有繳交。

## 繳交檔案
- 學生 Notebook（A自我檢查、B紀錄表）：`../../生成式AI應用開發_第12週_圖片理解與Vision_課堂簡化版_修訂版_學生版.ipynb`
- App：`../student/app.py`
- 原圖：`my_receipt.png`、`my_receipt_no_date.png`（另附錯誤測試用的 `broken.png`）
- 紀錄：`record_normal.json`、`record_no_date.json`

## 未測與限制
- 這次作業只做「收據抽取」，沒有用自己的圖做「圖片問答」
- detail 比較只跑了1次（課堂書桌圖）：這張小圖的 input tokens 在 auto 與 high 下相同，結果差異來自回答的隨機性，沒有多次重複測試
- 沒有測 HTTPS 網址與 Files API 的 file_id 送圖方式（第12節選讀）
- 沒有部署到 Streamlit Cloud
- 沒有使用教師實測紀錄，所有結果都是自己的 API
- 收據是乾淨的電腦產生圖片，沒有測拍照模糊、歪斜或手寫的情況
