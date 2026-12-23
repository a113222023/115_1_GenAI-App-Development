# 第14週作業：有上限的官方文件Agent

## 版本
| 項目 | 版本 |
|---|---|
| Python（App） | 3.14.6 |
| Streamlit | 1.63.0 |
| openai | 2.49.0 |
| 模型 | gpt-5.4-mini |

啟動方式見[App的README](../week14_agent_lite/README.md)。

## A：stop_reason
Notebook與`student/app.py`使用同一個函式，老師的註解全部保留。

| 測試（0次API） | 結果 |
|---|---|
| Colab的A檢查格 | 通過，8筆 |
| App離線按「執行」（Streamlit AppTest） | 顯示「A的8筆檢查通過；離線模式不送請求。」 |
| App勾選API但沒有金鑰 | 送出前停止，顯示「缺少OPENAI_API_KEY…」 |

## 第4節：五種情境（在Colab各執行一次，手寫示意）
| 情境 | 輪數 | 觀察 |
|---|---:|---|
| 正常 | 3 | 搜尋只有摘要，第2輪讀s1，第3輪回答 |
| 重查後不足 | 3 | 第1輪沒找到日期，換關鍵字再搜，仍說明不足 |
| 重複被擋 | 3 | 第2輪相同搜尋被A擋下，第3輪只能回答 |
| 搜尋超過2次 | 4 | 第3次搜尋被A擋下，第4輪只能回答 |
| 不在範圍 | 1 | 第1輪直接說明不在範圍 |

## 第8節：真實執行（Colab，表單題）
| 輪次 | 模型的選擇 |
|---|---|
| 1 | 搜尋`form submit button rerun widgets only when form is submitted` |
| 2 | 閱讀s1 |
| 3 | 回答：answered，引用s1；共4次Responses |

答案：表單內修改輸入值不會重新執行，按提交按鈕才會。答案引用的英文句子，在官方[Forms說明頁](https://docs.streamlit.io/develop/concepts/architecture/forms)都找得到。

## B：原文核對
見[B紀錄表](../week14_agent_lite/B紀錄表.md)。

| 題目 | 紀錄 | 9-1讀回 | 核對結果 |
|---|---|---|---|
| 正常 | [agent_record_normal.json](agent_record_normal.json) | 通過（Colab與本機） | 原文支持 |
| 可能不足 | [agent_record_insufficient.json](agent_record_insufficient.json) | 通過（本機） | 有一個說法不在讀到的原文裡 |

## 錯誤／限制紀錄
| 項目 | 內容 |
|---|---|
| 預期 | 答案只依讀到的原文；找不到4.0日期時回insufficient |
| 實際 | 回answered，並引用s6說FAQ提到「Release Schedule」，但讀到的3000字裡沒有這句 |
| 原因 | 閱讀只留前3000字；check_answer只檢查頁面有沒有讀到，不檢查說法 |
| 處理 | 沒有改老師的程式，在B紀錄表記下限制與可能的改法 |

## 請求次數
| 項目 | Responses | 其中搜尋 |
|---|---:|---:|
| Colab第8節 | 4 | 1 |
| App正常題 | 5 | 1 |
| App可能不足題 | 4 | 1 |
| **合計** | **13** | **3** |

## 未測與限制
- App兩題是用Streamlit AppTest操作`student/app.py`送出真實API，紀錄取自App的狀態，內容與下載按鈕相同；沒有在瀏覽器手動點下載
- 每題各只跑一次，結果每次可能不同
- A的程式與註解、兩題題目、原文核對、B紀錄表與本README由AI（Claude）協助完成
- 沒有部署到Streamlit Cloud
