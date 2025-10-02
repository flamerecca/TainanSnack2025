# 食材使用規格書（Ingredients Usage Spec）

版本：v1.0
狀態：初版
最後更新：2025-10-03

1. 目的（Purpose）
- 定義「食材（ingredients）」在商城各處的使用方式與一致規範，確保商品成份標示、顧客偏好/過敏避險、結帳提醒、出貨單與客服流程能準確且一致地運作。
- 作為產品、設計、工程與營運共同遵循的作業準則，並與食材資料庫規格保持同步。

1. 範圍（Scope）
- 涵蓋：商品建立/維護的食材標記、顧客偏好/過敏與食材的互動、前台顯示與搜尋、結帳避險邏輯、訂單快照、客服處理、後臺治理作業。
- 不含：食材資料庫欄位與遷移細節（見資料庫規格），供應商原料與批次追溯（另立文件）。

1. 名詞定義（Terms）
- 食材（Ingredient）：標準化字典項，具有唯一主名稱 name 與別名 aliases，可能隸屬過敏原群組 allergen_group。
- 過敏原群組（Allergen Group）：如 peanut、tree_nut、milk、egg、shellfish、fish、sesame、gluten、soy。

1. 角色與責任（R&R）
- 商品管理員：於建立/維護商品時，正確關聯 ingredients 與 may_contain 設定；維護配方變更版本。
- 後臺資料維護者：維護 ingredients 字典（新增、合併、下架、別名）；審核自由輸入候選。
- 前端/設計：依規格呈現食材、過敏標示與提醒層級；確保無障礙與可讀性。
- 後端/工程：提供高效 API、正確比對與快照、事件化紀錄；維持一致的驗證與授權。

1. 參考資料（References）
- 食材資料庫規格：docs/specs/database/ingredients-database.md
- 商城總體規格：docs/guides/mall-spec.md（含避險流程）
- 顧客過敏原規格：docs/guides/customer-allergens-spec.md
- 顧客不喜歡食物規格：docs/guides/customer-dislikes-spec.md
- 客戶規格書：docs/guides/customer-spec.md
- 客服處理規格：docs/guides/customer-service-spec.md

1. 資料與關聯（高階）
- products ↔ ingredients 多對多，pivot: product_ingredients(ingredient_id, product_id, may_contain:boolean)。
- users ↔ ingredients 多對多，pivot：
  - user_allergen_ingredients(ingredient_id, user_id, severity)
  - user_disliked_ingredients(ingredient_id, user_id)
- orders.metadata：保存下單時的 ingredients 快照、顧客偏好/過敏清單快照、比對結果與「已知悉」勾選。

1. 使用場景與流程（Scenarios）
7.1 商品建立與維護（Backstage）
- 建立/編輯商品時：
  - 必填：主要食材清單（選擇自 ingredients 字典，多選）。
  - 選配：may_contain（可能含）標示，用於交叉汙染或供應鏈不穩定之微量可能。
  - 版本化：配方變更需建立新版本，並標註生效日期；舊訂單沿用當時快照。
- 驗證：
  - 每筆 ingredient 必須 is_active=true；
  - 禁止重複加入相同 ingredient；
  - may_contain 需在前台以次要提示呈現。

7.2 前台顯示（商品詳情/列表）
- 顯示規則：
  - 「食材」區塊：主要食材以一般樣式列出；may_contain 以「可能含」標籤顯示。
  - 「過敏標示」：若商品 ingredients 含有 allergen_group，顯示警示標籤（如 fish、shellfish、soy）。
- 與顧客偏好互動：
  - 若顧客已登入且有過敏/不吃清單，於列表與詳情加上圖示提示（⚠️ 過敏、🚫 不吃）。

7.3 結帳避險（Checkout）
- 步驟：
  1) 系統彙整購物車內所有 SKU 的 ingredients 與其 allergen_group。
  2) 與顧客過敏/不吃清單比對。
  3) 命中過敏群組 → 強提醒（阻擋型）；需「已知悉」勾選方可繼續。
  4) 命中不吃（非過敏）或 may_contain → 弱提醒（非阻擋）。
- 紀錄：將比對結果、提示內容、勾選狀態寫入 orders.metadata。

7.4 客服與售後（CS）
- 工單側欄顯示：
  - 該訂單的成份與過敏快照、顧客偏好清單摘要。
- 快捷動作：
  - 一鍵將顧客在對話中新增的過敏/不吃加入其清單（需確認）。
- 爭議處理：若系統未正確提醒，優先退款並建立缺陷追蹤；已提醒則依政策處理。

7.5 搜尋與推薦
- 搜尋：前端 ingredients 搜尋支援 aliases；常見食材與過敏群組提供快速選。
- 推薦：排序時下調含顧客不吃食材之商品；對高嚴重度過敏群組商品直接排除。

1. UI/UX 指南（MVP）
- 標示：
  - 過敏強提醒使用高對比色與明確圖示；含可展開的命中清單。
  - may_contain 以次要色顯示「可能含」。
- 可及性：
  - 圖示需有替代文字；色盲友善配色；鍵盤可操作。
- 表單：
  - ingredients 選擇支援關鍵字模糊搜尋與標籤移除；避免一次提交過多。

1. API 與事件（參考）
- API（示例）：
  - GET /api/products/{id}/ingredients → {ingredients:[], may_contain:[]}
  - GET /api/ingredients?query=xx → {items:[{id,name,aliases,allergen_group}]}
  - PUT /api/me/allergens, PUT /api/me/dislikes（參見對應規格）
- 事件：
  - ProductIngredientsUpdated(product_id, diff, at)
  - CheckoutAllergenWarningTriggered(order_id, matched_ingredients, matched_groups, acknowledged)
  - UserUpdatedPreferences(user_id, diff, at)

1. 驗收標準（QA）
- 商品：可為商品新增/移除 ingredients；may_contain 可設定並前台顯示。
- 顧客互動：登入顧客在商品列表/詳情可看到過敏/不吃提示。
- 結帳：命中過敏群組觸發強提醒且未勾選不可繼續；命中不吃或 may_contain 顯示弱提醒。
- 快照：orders.metadata 具備命中明細與勾選紀錄；客服頁面可查。

1. 非功能性需求（NFR）
- 效能：
  - ingredients 搜尋 P95 < 120ms；
  - 商品詳情含食材區塊 P95 < 250ms。
- 可用性：
  - 行動優先；提醒文案簡潔清楚；
  - 多語系名稱展示（未來擴充時保留 key）。
- 可觀測性：
  - 記錄熱門 ingredients、過敏提示觸發率、may_contain 出現率；
  - 各步驟事件化以利追蹤。

1. 風險與緩解
- 同義詞/口語過多 → 使用 aliases 與審核合併流程；建立重複檢測工具。
- 配方變更未同步 → 配方版本化與審核節點；定期稽核商品-ingredients 關聯。
- may_contain 濫用導致體驗不佳 → 制定使用準則與審核，必要時提供層級（低/中/高）與對應提示策略。

1. 未來擴充
- 多語系 ingredients 字典與國家過敏標準（FDA）對照。
- 群組層級偏好/過敏（如對整個 tree_nut）的標記與比對。
- 智能推薦：依顧客偏好學習，動態調整排序與替代品建議。
