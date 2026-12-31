### 🔍 AI 根因診斷
在處理 Gemini API 回傳的 BatchChannelPreviews 結構化輸出時，若 Pydantic 模型驗證結果（batch_res）裡面的 items 項目可能包含 None，直接疊代或取用其屬性會導致 'NoneType' object is not subscriptable 或屬性存取錯誤。同時呼叫端對 API 回傳防禦性不足，導致未預期的 None 物件造成崩潰。

### 🛠️ 修復策略
在呼叫 call_gemini_smart 取得批次預覽結果後，增加嚴格的防禦性檢查，確保 batch_res 及其 items 不為 None，且在迴圈中逐一驗證每一個 item 是否有效以及是否包含對應的 video_id，避免存取 None 物件發生錯誤。