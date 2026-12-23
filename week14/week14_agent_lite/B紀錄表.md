# 第14週｜B紀錄表：打開原文核對



## 題目1：正常
問題：Streamlit的st.cache_data和st.cache_resource分別適合快取什麼？請找官方依據。
紀錄：[agent_record_normal.json](../homework/agent_record_normal.json)

| 輪次 | 模型選了什麼 | 結果是什麼 | 為什麼下一步這樣選 |
|---|---|---|---|
| 1 | 搜尋`st.cache_data st.cache_resource what to cache difference`（Streamlit） | 摘要＋12個候選頁面 | 只有摘要、沒有原文，要先讀頁面 |
| 2 | 閱讀s4（st.cache_data） | 讀到3000字 | 只讀到其中一個函式，還缺st.cache_resource |
| 3 | 閱讀s5（st.cache_resource） | 讀到3000字 | 兩個函式的原文都有了 |
| 4 | 回答 | answered，引用s4、s5 | 最後一輪，本來就只能回答 |

| 核對項目 | 內容 |
|---|---|
| 結束原因／Responses次數 | answered／5次（問模型4＋搜尋1） |
| 答案中的一個具體說法 | st.cache_data的每個呼叫者會拿到自己的副本 |
| 引用的代號與網址 | s4，https://docs.streamlit.io/develop/api-reference/caching-and-state/st.cache_data |
| pages裡的原文 | "Each caller of the cached function gets its own copy of the cached data." |
| 重新讀取官方頁面，原文是否支持 | 支持，頁面上有同一句 |

## 題目2：可能不足
問題：Python官方文件有沒有公布Python 4.0的確定發布日期？
紀錄：[agent_record_insufficient.json](../homework/agent_record_insufficient.json)

| 輪次 | 模型選了什麼 | 結果是什麼 | 為什麼下一步這樣選 |
|---|---|---|---|
| 1 | 搜尋`Python 4.0 release date official`（Python） | 摘要說沒找到日期＋10個候選頁面 | 摘要提到FAQ，所以去讀FAQ |
| 2 | 閱讀s6（General Python FAQ） | 讀到前3000字，沒有提到4.0或發布時程 | 沒有再搜尋或改讀別頁，直接回答 |
| 3 | 回答 | answered，引用s6 | 結束 |

| 核對項目 | 內容 |
|---|---|
| 結束原因／Responses次數 | answered／4次（問模型3＋搜尋1） |
| 答案中的一個具體說法 | FAQ提到未來版本要看「Python X.Y Release Schedule」這類PEP |
| 引用的代號與網址 | s6，https://docs.python.org/3/faq/general.html?highlight=__doc__ |
| pages裡的原文 | **找不到這句**；程式讀到的3000字只到「Why was Python created in the first place?」 |
| 重新讀取官方頁面，原文是否支持 | 完整頁面有這句（約第14500字），但在程式讀取範圍之外 |

**判斷：**這個說法本身是對的，但依據不是模型讀到的原文，應該是來自第1輪的搜尋摘要，違反「只依讀到的原文回答」。
「沒有公布4.0日期」也只能說「這次搜尋和這一頁沒有看到」，不能證明官方任何地方都沒寫。比較合適的狀態是insufficient。

## 錯誤或限制
- check_answer只檢查引用的頁面有沒有讀到原文，不檢查說法是否真的在原文裡，所以題目2通過了格式檢查與9-1讀回。
- 閱讀工具只留前3000字，長頁面後段的內容讀不到。
- 可能的改法（沒有實作）：加長讀取字數，或要求答案附上原文句子，由程式檢查那句話是否在pages裡。
