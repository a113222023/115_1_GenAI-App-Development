# 第13週作業：Tool Calling與官方文件查核

## 版本
| 項目 | 版本 |
|---|---|
| 模型 | gpt-5.4-mini |
| Python（App） | 3.14.6 |
| Streamlit | 1.63.0 |
| openai | 2.49.0 |

## 啟動方式
在`week13`資料夾執行：

1. `py -3.14 -m venv .venv`
2. `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`
3. 由`.env.example`複製成`.env`並填入自己的金鑰（已列入`.gitignore`，不上傳）
4. `.\.venv\Scripts\python.exe -m streamlit run student/app.py`

預設0次API；勾選「啟用真實API」後，每次提交最多2次Responses＋1次搜尋工具。

## A：build_search_task
Notebook與`student/app.py`使用同一個函式。App離線測試（Streamlit AppTest，0次API）：

| 輸入 | 預期 | 實際 |
|---|---|---|
| Streamlit／前後有空白的關鍵字 | 去空白，網域為docs.streamlit.io | 符合 |
| Python／f-string | docs.python.org、www.python.org | 符合 |
| 不在範圍／weather | 停止，不搜尋 | 顯示「這題不屬於Python或Streamlit官方文件，本週不搜尋」 |
| 空白、81字元的關鍵字 | 拒絕 | 顯示「search_query須為1至80字元」 |
| 問題空白 | 拒絕 | 顯示「問題須為1至300字元」 |
| 勾選API但沒有金鑰 | 付費前停止 | 顯示「請設定OPENAI_API_KEY，不顯示或提交金鑰」 |

## B：來源查核
見[來源查核紀錄](../來源查核紀錄.md)。

| 題目 | 查核紀錄 | 15-1讀回 |
|---|---|---|
| 正常 | [web_search_record_normal.json](web_search_record_normal.json) | 通過，引用數2 |
| 不足 | [web_search_record_insufficient.json](web_search_record_insufficient.json) | 通過，引用數2 |

15-1在Colab執行時，檔名分別是`web_search_record.json`與`web_search_record (1).json`；Notebook最後保留正常題的輸出。

## 第16節選讀：直接搜尋
同一題不呼叫prepare_search，由程式直接指定`docs.streamlit.io`，一次Responses就完成。

| 比較 | 兩階段（第11、13節） | 直接搜尋（第16節） |
|---|---|---|
| Responses／搜尋工具 | 2／1 | 1／1 |
| 誰決定網域 | 模型判斷scope，A對應網域 | 程式直接指定Streamlit |
| 答案 | 根目錄或入口檔同一層 | 相同 |
| 引用 | App dependencies、File organization | 相同兩頁 |

題目範圍固定時，直接搜尋比較省；要由模型判斷範圍時，才需要第一階段。這裡各只跑一次，不能比較兩種做法的穩定度。

## 錯誤／邊界紀錄：關鍵字填成網址
| 項目 | 內容 |
|---|---|
| 預期 | search_query含網址時，A要擋下，不產生搜尋規格 |
| 實際 | 輸入`https://docs.streamlit.io`，顯示「search_query不可含網址或換行」，沒有規格，0次API |
| 原因 | 能搜尋的網域要由程式依scope決定，不能從關鍵字指定網站 |
| 處理 | 關鍵字改成`requirements.txt dependencies` |
| 重測 | 同一畫面重新提交，得到`allowed_domains=["docs.streamlit.io"]`，舊錯誤已清除 |

## 請求次數
| 項目 | Responses | 搜尋工具 |
|---|---:|---:|
| Notebook正常題（第11、13節目前保留的輸出） | 2 | 1 |
| App離線測試 | 0 | 0 |
| App正常題（重做，為了取得查核紀錄） | 2 | 1 |
| App不足題 | 2 | 1 |
| Notebook第16節選讀（直接搜尋） | 1 | 1 |
| **合計（已確認的最少次數）** | **7** | **4** |

Notebook第11、13節先前是否重複執行過已不記得，實際次數可能更多。超過老師所寫的4次Responses＋2次搜尋，是因為正常題在App重做了一次，另外做了第16節選讀。

## 未測與限制
- App的兩題是用Streamlit AppTest操作`student/app.py`送出真實API，紀錄取自App的狀態，內容與下載按鈕相同；沒有另外在瀏覽器手動點下載
- 兩題各只跑一次，沒有重複測試
- B表的原文摘要與本README由AI（Claude）協助整理
- 沒有部署到Streamlit Cloud
- 搜尋結果每次可能不同；官方文件也可能更新
