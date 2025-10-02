# 顧客不喜歡食物規格書（Customer Dislikes Spec）

版本：v1.0  
狀態：初版  
最後更新：2025-10-03

1. 目的與願景
- 以標準化方式紀錄顧客「不喜歡食材」清單，於瀏覽、推薦與結帳階段提供友善提醒與避險，降低退換貨與客服成本。
- 與「食材字典（ingredients）」與「過敏原」並列，形成偏好與風險的雙軸資訊。

1. 範圍（Scope）
- 涵蓋：資料模型（pivot）、前後端互動、表單驗證、結帳提醒與訂單快照、客服整合、驗收與 NFR。
- 不含：推薦排序演算法細節（另見 mall-spec 的推薦章節）。

1. 名詞定義
- 不喜歡（Dislike）：顧客主觀上不想吃或不偏好的食材，非醫療風險；應在 UI 中以次要提醒呈現。
- 食材（Ingredient）：統一定義於食材字典；支援名稱與 aliases 搜尋。參見 docs/specs/database/ingredients-database.md。

1. 角色與權限（MVP）
- 訪客：於結帳可臨時標記不喜歡（會以 session 暫存，不入庫）。
- 會員：可在會員中心維護不喜歡清單；結帳沿用並可即時增修。
- 後臺管理員：檢視顧客清單、協助維護（與顧客確認後）。

1. 資料模型（建議）
- user_disliked_ingredients（pivot）：
  - user_id: bigint, fk users.id
  - ingredient_id: bigint, fk ingredients.id
  - created_at: timestamp（首次加入時間）
- 補充欄位（可選）：source enum{'user','customer_service','import'}、note varchar(100) 以記錄來源與備註。

1. 前後端整合
- 會員中心：
  - 清單檢視、搜尋新增（多選）、移除；支援模糊搜尋與常見快速選（例如「香菜」「蔥」「蒜」）。
  - 新增時如輸入自由文字，建立「候選食材」請求，由後臺審核後合併至 ingredients。
- 商品頁/列表：
  - 以標籤或圖示顯示「含顧客不喜歡」提示（次要色，例如 🚫）。
- 結帳：
  - 依購物車 SKU 的 ingredients 交集計算提醒：命中「不喜歡」→ 顯示次要提醒；仍可繼續結帳。
  - 將提醒結果摘要寫入 order.metadata（含命中食材清單）。
- 訂單：
  - metadata 快照包含顧客當下的不喜歡清單（ids + names），供售後與分析。
- 客服：
  - 工單側欄顯示顧客不喜歡；一鍵加入顧客方才陳述的新不喜歡食材。

1. API 與事件（參考）
- API：
  - GET /api/me/dislikes → 取得顧客不喜歡 ingredients（支援 ?q= 關鍵字）
  - PUT /api/me/dislikes → body: { ingredient_ids: number[] }（全量覆寫）
  - POST /api/me/dislikes → body: { ingredient_id: number }（單筆新增）
  - DELETE /api/me/dislikes/{ingredient} → 移除單筆
  - POST /api/me/dislikes/candidates → body: { name: string }（提報候選）
- 事件：
  - UserUpdatedDislikes（payload 含 user_id, added_ids, removed_ids, count）
  - CheckoutDislikesHit（payload 含 order_id, user_id, hit_ingredient_ids, hit_product_ids）

1. 表單與驗證（建議）
- 新增/覆寫：ingredient_ids 為現有 ingredients 的 id，數量上限 200；重複自動去重。
- 移除：若 id 不存在於清單則忽略（冪等）。
- 候選提報：name 長度 1–50；去除空白與特殊字元；建立審核工單或候選表。

1. UX 指南
- 視覺：不喜歡提示使用次要色與圖示，不搶過敏強提醒注意力。
- 互動：
  - 支援 wire:model.live 搜尋（Livewire 3）與 300ms debounce。
  - 加入/移除即時回饋（Toast/Badge 動畫），支援行動端單手操作。
- 可用性：提供常見快速選清單（本地快取），並於站內學習熱門不喜歡項。

1. 與其他模組整合
- Ingredients：唯一資料源；透過多對多維護。見 docs/specs/database/ingredients-database.md。
- Customer Spec：對應 users 與偏好流程。見 docs/guides/customer-spec.md。
- Allergens Spec：與過敏雙軌運作；過敏優先級高於不喜歡。見 docs/guides/customer-allergens-spec.md。
- Mall/Checkout：結帳提醒與 order.metadata 快照。見 docs/guides/mall-spec.md。
- Customer Service：工單側邊欄顯示與一鍵新增。見 docs/guides/customer-service-spec.md。

1. 驗收標準（QA）
- 會員中心可搜尋/新增/移除不喜歡；清單即時更新且去重。
- 商品頁與結帳可顯示不喜歡命中提醒；不阻斷付款流程。
- 訂單 metadata 正確保存當下不喜歡清單與命中摘要。
- 客服可一鍵新增；資料正確寫入 pivot。

1. 非功能性需求（NFR）
- 效能：
  - 不喜歡清單讀取 P95 < 120ms（可快取）；
  - 搜尋 ingredients P95 < 120ms。
- 可用性：行動優先；即時儲存；錯誤友善（網路中斷可重試）。
- 可觀測性：事件化追蹤新增/移除與結帳命中率；建儀表板觀測趨勢。

1. 風險與緩解
- 同義詞/口語差異導致漏標 → 使用 aliases 與審核合併；在搜尋加入別名。
- 顧客於結帳臨時新增但未登入 → 以 session 暫存，付款後提示註冊/登入同步清單。
- 過度提醒造成干擾 → 僅於命中時在結帳呈現一次，避免多處重複彈窗。

1. 未來擴充
- 偏好權重：引入權重（dislike_weight 1–3）以更精細地影響推薦排序。
- 類別層級：支援對食材類別（例如「香菜/蔥/蒜」一組）整體不喜歡設定。
- 自動學習：依瀏覽/加購/退貨行為推測候選不喜歡項，提供一鍵確認加入。
