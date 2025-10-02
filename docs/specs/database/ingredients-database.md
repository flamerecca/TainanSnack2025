# 食材資料庫（Ingredients Database）規格文件

1. 目的
- 建立標準化的「食材」資料庫，作為不喜歡吃與過敏標記的權威字典，支援結帳避險、客服備註、撿貨/廚房單顯示與推薦系統過濾。

2. 範圍
- 平台：Web / PWA / Backstage。
- 內容：資料模型、關聯（與用戶、商品）、前後端流程、資料治理與維護、驗收與 NFR、風險與未來擴充。
- 不含：供應商原料批次與 COA 細節（另立文件）。

3. 名詞定義
- 食材（Ingredient）：可被商品（SKU）使用或顧客標記喜好/過敏的基礎字典項。
- 過敏原群組（Allergen Group）：如 peanut、tree_nut、milk、egg、shellfish、fish、sesame、gluten、soy 等。
- 別名（Aliases）：同義或口語名稱（如「香菜」「芫荽」「香菜末」）。

4. 資料模型（建議）
- ingredients：
  - id: bigint
  - uuid: UUID
  - name: string unique（標準化主名稱）
  - aliases: json（例如 ["芫荽","香菜末"]）
  - allergen_group: string nullable（例如 'peanut','milk','shellfish'）
  - is_active: boolean default true
  - metadata: json nullable（顏色/圖示/警語）
  - created_at, updated_at
- 關聯（多對多）：
  - users ↔ ingredients
    - user_disliked_ingredients（pivot）：user_id, ingredient_id, created_at
    - user_allergen_ingredients（pivot）：user_id, ingredient_id, severity enum{'low','medium','high'} nullable, created_at
  - products ↔ ingredients（選配）：
    - product_ingredients（pivot）：product_id, ingredient_id, may_contain(boolean)（可能含），created_at

5. 前後端流程（最小可行）
- 前端：
  - 會員中心/結帳表單載入 ingredients（可分「常見不喜歡」「常見過敏原」），支援搜尋與多選；自由輸入將以候選提報。
  - 顯示：過敏類以警示色顯示（⚠️），不喜歡以次要色（🚫）。
- 後端：
  - 審核流程：自由輸入的候選食材需由 Backstage 管理員合併至 ingredients 或拒絕。
  - 關聯維護：寫入/移除 user_disliked_ingredients 與 user_allergen_ingredients；建立訂單時可將當下清單快照到 order.metadata。
  - 商品關聯：商品建立/維護時連結 ingredients；提供 may_contain 以表示可能含。

6. 資料治理與維護
- 命名規範：name 採小寫儲存，展示時地區化格式化；aliases 去重去空白。
- 分類：allergen_group 採固定字典；必要時支援多值（未來擴充）。
- 清理：定期合併重複/相近詞；建立 redirect 映射（aliases）。
- 審計：新增/修改/合併/下架皆寫入 audit_logs（Backstage）。

7. 整合點
- 客人過敏原紀錄規格：docs/guides/customer-allergens-spec.md（與食材多對多關聯）。
- 顧客不喜歡食物規格：docs/guides/customer-dislikes-spec.md（與食材多對多關聯）。
- 訂單管理：出貨單/廚房單顯示 ingredients 名稱與過敏警示。
- 客服管理：在工單中快速新增/查詢顧客的不喜歡與過敏食材。
- 會員等級/活動：可作為分眾避免推播含特定過敏原之商品。

8. 驗收標準（QA）
- 字典：ingredients 可新增/編輯/下架；aliases 被納入搜尋；allergen_group 可設定。
- 關聯：
  - 能為用戶新增/移除不喜歡與過敏食材（多對多）；過敏可含 severity。
  - 商品可關聯 ingredients，訂單可讀取並於撿貨/廚房單顯示。
- 表單：會員中心/結帳可搜尋並選取；自由輸入能提報候選並待審。

9. 非功能性需求（NFR）
- 效能：ingredients 搜尋 P95 < 120ms；前端載入常見清單 < 80ms（快取）。
- 可用性：Backstage 能即時新增字典並對前台生效；支援國際化名稱。
- 可觀測性：記錄查詢量、熱門食材與過敏群組分佈；審核決策留痕。

10. 風險與限制
- 過多同義詞導致去重困難；需建立一致的合併規範與審核流。
- 商品配方變更未及時更新 ingredients 造成誤判；需與生產/品保流程銜接與定期稽核。

11. 未來擴充
- 多語系名稱欄位（name_zh/name_en 等）與 i18n。
- 過敏群組多值支援與國家標準（如 FDA/EFSA）對照。
- 與供應商原料批次/COA、過敏追溯系統整合。
