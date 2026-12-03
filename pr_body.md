### 🔍 AI 根因診斷
在 main.py 處理 Gemini API 回傳結果時，`call_gemini_smart` 可能會因為模型內容解析失敗回傳 `None`，但在後續的程式碼中直接調用了 `getattr(batch_res, 'items', None)`，而當 `batch_res` 為 `None` 時，嘗試对其進行屬性存取或迴圈迭代將引發 AttributeError，但在部分 Python 版本或結構中未妥善防禦 `NoneType` 導致 TypeError: 'NoneType' object is not subscriptable 或屬性錯誤。更明確地說，當 `call_gemini_smart` 回傳 `None`，或當雷達審閱的 `review` 回傳 `None` 時，若直接進行 `review.score` 等屬性調用便會觸發 `NoneType` 錯誤。

### 🛠️ 修復策略
在調用 `call_gemini_smart` 後，必須全面增加對回傳結果（如 `batch_res` 和 `review`）的 `None` 檢查與防禦性編程。確保在進行任何屬性存取或迭代前，該物件確實存在且不為 `None`。