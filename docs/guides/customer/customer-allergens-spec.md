# 顧客過敏原紀錄規格書（Customer Allergens Spec)

版本：v1.0  
狀態：初版  
最後更新：2025-10-03

1. 目的與願景
- 建立「如何紀錄與運用顧客對食物過敏原」的統一規格，降低過敏風險、提升資訊透明，支援結帳避險、客服判案與後續追蹤。
- 與「食材字典（ingredients）」高度一致，形成從商品配方 → 顧客偏好/過敏 → 結帳提示 → 訂單快照 → 客服處理的閉環。

1. 範圍（Scope）
- 涵蓋：資料模型、關聯、前後端流程、表單與驗證、結帳避險、事件與審計、與客服/訂單/報表整合、驗收與 NFR。
- 不含：臨床醫療建議與醫療判斷（僅提供標示與流程避險）。

1. 名詞定義
- 過敏原（Allergen）：會引發顧客過敏反應之物質，於本系統以 ingredients 與其 allergen_group 來描述。
- 過敏原群組（Allergen Group）：如 peanut、tree_nut、milk、egg、shellfish、fish、sesame、gluten、soy 等。
- 嚴重度（Severity）：顧客自行標記或客服補錄的主觀嚴重程度，枚舉 {low, medium, high}。

1. 資料模型（MVP）
- 依賴字典：ingredients（參見 docs/specs/database/ingredients-database.md）
- 關聯（多對多）：
  - user_allergen_ingredients（pivot）
    - user_id: bigint
    - ingredient_id: bigint
    - severity: enum{'low','medium','high'} nullable
    - created_at: timestamp
  - 擴充（選配）：user_allergen_groups 以群組層級標記（避免遺漏子食材），欄位同上（未來可加）。
- users 建議欄位：last_login_at、marketing_opt_in、tags 等參見 docs/guides/customer-spec.md。
- orders.metadata：保存下單時顧客過敏清單快照與「已知悉」勾選記錄。

1. 前後端流程
5.1 建立與維護
- 入口：會員中心「偏好與過敏」、結帳頁提示區。
- 操作：
  - 搜尋 ingredients（支援 aliases），選取後加入過敏清單；可選嚴重度。
  - 自由輸入若無對應字典 → 建立候選，後臺審核合併或駁回。
  - 刪除或調整嚴重度需二次確認（避免誤清空造成風險）。

5.2 顯示與提醒
- 商品列表/詳情：若商品 ingredients 與顧客過敏清單或其群組相交，顯示明顯警示（圖示/標籤）。
- 結帳：
  - 命中過敏群組 → 強提醒（阻擋型），需勾選「已知悉風險」方可繼續。
  - 命中不吃而非過敏 → 弱提醒（非阻擋），供參考。
- 將提醒結果與勾選狀態寫入 orders.metadata。

5.3 客服與售後
- 客服檢視工單時側邊欄顯示顧客過敏清單與本訂單快照；可一鍵新增顧客新陳述之過敏項。
- 若過敏案件成立且系統未提醒 → 優先退款與內部缺陷追蹤；若已提醒且顧客仍下單 → 依政策處理與紀錄。

1. 表單與驗證
- 過敏食材選取：0..n；每筆 ingredient_id 需存在且 is_active=true。
- severity：可選，值域 {low, medium, high}。
- 自由輸入候選：長度 <= 50，去前後空白；建立人與時間留痕。
- 防呆：
  - 同一 ingredient 不得重複加入。
  - 若在 7 天內移除 high 嚴重度過敏，結帳仍提示一次弱提醒。

1. API 與事件（參考設計）
- API（示例，以 Auth 為前提）：
  - GET /api/me/allergens → 回傳 ingredients 與 severity 陣列。
  - PUT /api/me/allergens → 接受 [{ingredient_id, severity}] 批次更新（全量覆蓋或差異更新，採專案慣例）。
  - POST /api/ingredients/candidates → 上報自由輸入候選。
- 事件：
  - UserUpdatedAllergens（payload: user_id, diff, at）
  - CheckoutAllergenWarningTriggered（order_id, user_id, items, matched_ingredients, matched_groups, acknowledged:boolean）

1. 與資料字典/商品/訂單整合
- 字典：統一使用 ingredients 與 allergen_group；aliases 做搜尋映射。
- 商品：products ↔ ingredients 多對多；支援 may_contain 表示「可能含」。
- 訂單：建立時寫入快照（顧客過敏清單、購物車 ingredients、比對結果、是否已知悉）。

1. 可觀測性與審計
- 事件化：記錄過敏強提醒觸發率、已知悉勾選率、後續客服過敏相關工單數。
- 審計：
  - 變更顧客過敏清單需寫入 audit_logs（who/when/what）。
  - 工單採取退款/補寄時，ticket_actions 記錄原因 'allergen' 與對應 order_id。

1. 驗收標準（QA）
- 能新增/移除/修改顧客過敏食材與嚴重度，並正確反映在會員中心與結帳。
- 結帳：當購物車含有過敏群組命中時，強提醒必須出現且未勾選不可繼續；提醒與勾選有紀錄於訂單。
- 客服：在工單詳情可看到顧客過敏摘要與該訂單快照；可一鍵新增過敏項至顧客檔案。
- 字典：aliases 搜尋命中，關聯正確；may_contain 能觸發提示（等級可調）。

1. 非功能性需求（NFR）
- 效能：
  - ingredients 搜尋 P95 < 120ms；顧客檔案載入含過敏清單 P95 < 200ms。
- 可用性：
  - 行動優先；提示文案清楚，不以醫療建議表述；強提醒具高對比與可及性。
- 安全與隱私：
  - 僅保存必要資料；傳輸/靜態加密敏感資訊；遵循最小權限原則。

1. 風險與緩解
- 同義詞/口語造成漏標 → 強化 aliases 與審核流程；前台提供常見過敏原快速選。
- 配方版本變更未同步 → 商品配方版本化與稽核；訂單保存快照以還原情境。
- 使用者誤刪過敏標記 → 二次確認與短期內仍顯示弱提醒。

1. 未來擴充
- 群組層級標記 user_allergen_groups 與國際標準對照（FDA）。
- 風險分層：對 high 嚴重度提供自動阻擋下單的策略開關。
- 推薦系統整合：在排序與推薦中排除高風險品項。

參考文件：
- docs/specs/database/ingredients-database.md
- docs/guides/mall-spec.md（過敏避險流程）
- docs/guides/customer-spec.md（整體客戶資料）
- docs/guides/customer-service-spec.md（客服過敏爭議 SOP）
