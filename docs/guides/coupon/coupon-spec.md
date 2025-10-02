# 優惠券規格書（Coupon Spec)

版本：v1.0
狀態：初版
最後更新：2025-10-03

1. 目的與願景
- 建立一致、可擴充的優惠券（Coupon）規格，支援商城促銷、客服補償、會員經營與報表分析。
- 與訂單、客戶、結帳流程緊密整合，確保運算正確、體驗清楚、防濫用可稽核。

1. 範圍（Scope）
- 涵蓋：資料模型、類型與計價、適用與排除、疊加規則、兌換與驗證流程、後台維運（Filament）、API/事件、驗收與 NFR。
- 不含：第三方行銷自動化工具對接（另案）。

1. 名詞定義（Terms）
- 優惠券（Coupon）：具備代碼（code）或自動套用規則的折抵單位。
- 促銷（Promotion）：一組條件與效果的規則集合，可生成或不生成券碼（本規格聚焦券碼，亦兼容自動套用）。
- 使用次數（Redemption）：單一券在整站/單一用戶可使用的次數限制。
- 訂單小計（Subtotal）：商品金額合計，未含運費與其他折扣；結合 mall-spec 定義。

1. 角色與權限（MVP）
- Admin：建立/編輯/停用券、匯入/匯出、查看報表與審計。
- Ops/CS：查詢券、發放指定券、為客訴建立一次性補償券、在工單中查看與核銷（需權限）。
- Customer：在購物車/結帳輸入代碼，或自動套用符合條件之活動券。

1. 資料模型（建議）
- coupons：
  - id, uuid
  - code string unique（可空：代表自動套用型）
  - name string（對內管理名稱）
  - type enum{'fixed','percent','free_shipping','buy_x_get_y'}（MVP 支援前 3 類）
  - value decimal(10,2) nullable（fixed/percent 使用；percent 以 0–100 表示）
  - max_discount decimal(10,2) nullable（限最高折抵，僅 percent 有效）
  - starts_at, ends_at nullable（生效期間）
  - min_subtotal decimal(10,2) default 0（門檻）
  - applicable_scopes json nullable（適用範圍：全站/分類/商品/標籤/首次下單等）
  - exclude_scopes json nullable（排除範圍）
  - user_limit int nullable（單一用戶可用次數）
  - total_limit int nullable（全站可用次數）
  - stack_rule enum{'none','with_free_shipping','same_brand_only','non_conflicting'} default 'none'
  - auto_apply boolean default false（符合即自動套用）
  - is_active boolean default true
  - metadata json nullable（文案、顯示優先序、來源渠道）
  - created_at, updated_at
- coupon_redemptions：
  - id, coupon_id, user_id nullable, order_id nullable, code_snapshot, discount_amount, created_at
- 建議索引：code, starts_at/ends_at, is_active, auto_apply；redemptions 上的 coupon_id, user_id。

1. 類型與計價（MVP）
- fixed（固定金額）：直接折抵指定金額，不低於 0；可設 min_subtotal。
- percent（百分比）：依小計乘以百分比，向下取兩位；可設 max_discount 上限。
- free_shipping（免運）：將配送費用折抵為 0；若多配送方式，取將被選擇之配送費。
- 計算順序（建議）：
  1) 先計算商品小計
  2) 套用金額/百分比券（可依排序與 stack_rule 控制是否可疊）
  3) 計算運費
  4) 再套用免運券
  5) 稅額（若有）於折扣後計算

1. 適用與排除（applicable_scopes/exclude_scopes 範例結構）
- applicable_scopes：
  - { type: 'sitewide' }
  - { type: 'category', ids: ["soups","rice"] }
  - { type: 'product', ids: [123,456] }
  - { type: 'tag', values: ["launch","bundle"] }
  - { type: 'first_order', value: true }
  - { type: 'user_segment', values: ["vip","silver"] }
- exclude_scopes：同上結構，用於排除衝突範圍。

1. 疊加規則（Stacking）
- none：不可與其他券同時使用。
- with_free_shipping：可與免運券疊加，但不可與其他金額/百分比券併用。
- same_brand_only（若未來有品牌分類）：限制可疊加在同一品牌類別內。
- non_conflicting：只要作用於不同商品集合即可疊加（需明確檢查範圍交集）。

1. 兌換與驗證流程（Checkout）
- 入口：
  - 購物車/結帳輸入代碼欄位；或自動套用區域（auto_apply=true）。
- 步驟：
  1) 使用者輸入代碼 → 正規化（trim, upper）
  2) 查詢 coupons by code 並檢查 is_active、期間、total_limit/user_limit
  3) 計算購物車上下文：小計、運費前估算、商品/分類集合、使用者分眾、是否首次下單
  4) 檢查 applicable_scopes 與 exclude_scopes
  5) 檢查疊加規則與目前已套用券清單
  6) 計算折抵金額或免運，產生預覽（preview）
  7) 通過則暫存於 session/cart state；提交訂單時再次驗證與落地
  8) 下單成功：寫入 coupon_redemptions 與 order.metadata.coupons（包含計算明細）
- 取消/失敗：一旦支付失敗且訂單取消，應回滾 total_limit（若有鎖定機制，採最終成功才計數）。

1. 後台（Filament）管理（參考 backstage-spec）
- 列表：搜尋（code/name）、篩選（狀態、期間、類型、auto_apply）、排序（建立時間/生效時間）。
- 建立/編輯：
  - 基本：name, code（隨機生成/手填唯一）, type, value, max_discount
  - 規則：starts_at/ends_at, min_subtotal, applicable_scopes/exclude_scopes（JSON 編輯器或表單化）
  - 限制：user_limit, total_limit, stack_rule, auto_apply, is_active
  - 文案：前台展示文案、條款連結
- 檢視：當前與歷史 redemptions、轉換率、營收影響估算（簡表）。
- 快捷：在客服工單頁面快速生成一次性券（prefix + 隨機碼，有效期短、user_limit=1）。

1. API 與事件（參考設計）
- API（示例）：
  - POST /api/coupons/validate → body: { code, cart:{items:[{product_id, qty}], user_id?} } → { valid, reason?, preview:{discount, type} }
  - GET /api/coupons/auto-apply → query: cart 上下文 → { items:[...] }（符合的自動套用清單，已做去衝突）
  - POST /api/coupons → 後台建立（需 Auth/Policy）
- 事件：
  - CouponValidated(code, user_id, valid, reason, at)
  - CouponApplied(code, user_id, order_id, discount_amount, at)
  - CouponAutoApplied(code, user_id, cart_hash, discount_amount, at)

1. 表單與驗證
- code：英數與 -/_，長度 3–32，大小寫不敏感；前後空白去除。
- value：
  - fixed: 0.01–999999.99
  - percent: 1–100（可允許小數 0.1–100）；若設 max_discount，於計算時 clamp。
- 期間：ends_at >= starts_at；若皆空則視為無限期（不建議）。
- 門檻：min_subtotal >= 0。
- 範圍：applicable_scopes/exclude_scopes 結構需通過 schema 驗證；兩者不可同時命中同一條件。
- 限制：user_limit/total_limit 為正整數或空。
- 疊加：根據 cart 現況校驗，不得與既有券衝突。

1. UX 指南
- 輸入框：支援即時預檢（debounce 300ms）與成功/失敗狀態提示；錯誤文案清楚（過期、未達門檻、已達上限）。
- 清單：顯示已套用的券與效果；可一鍵移除；若疊加限制導致無法加上，新券需提示原因。
- 自動套用：顯示「已自動套用」標籤與折抵明細；避免與手動券產生混淆。
- 無障礙：表單錯誤對應 aria-describedby；顏色對比符合 AA。

1. 濫用防治與一致性
- 核銷點：以「訂單成功」為準計數，避免被占用但未付款的情況。
- 綁定：一次性補償券可綁定 user_id 或 email/phone hash。
- 頻率限制：validate API 需有速率限制；輸入嘗試錯誤過多暫停。
- 審計：所有建立/變更/核銷動作寫入 audit_logs（who/when/what）。

1. 與其他模組整合
- Mall（docs/guides/mall-spec.md）：與購物車、結帳、運費計算流程對齊。
- Customer（docs/guides/customer-spec.md）：首購、分眾（tier/tags）等條件需可讀取用戶屬性。
- Customer Service（docs/guides/customer-service-spec.md）：客服補償流產生一次性券與追蹤。
- Ingredients Usage（docs/guides/ingredients-usage-spec.md）：與過敏/不喜歡無直接運算，但券文案與分眾可參考。
- Backstage（docs/guides/backstage/backstage-spec.md）：管理介面與報表。

1. 驗收標準（QA）
- 類型：fixed/percent/free_shipping 可正確計算並顯示。
- 條件：min_subtotal、期間、生效狀態生效；不符合時明確錯誤。
- 疊加：遵守 stack_rule；with_free_shipping 可與免運併用，其餘情境正確阻擋。
- 限制：user_limit/total_limit 正確遞減與回滾（訂單取消/失敗不計）。
- 自動套用：當存在多張自動券時，系統挑選最優惠且不衝突的組合。
- 訂單：order.metadata.coupons 保存代碼、類型、折抵額、計算基礎與時間。

1. 非功能性需求（NFR）
- 效能：
  - validate/auto-apply API P95 < 120ms（以快取與索引支援）。
  - 結帳計算總時延新增 < 30ms。
- 可用性：
  - 錯誤文案在 2 行內可理解；行動端操作便利。
- 可觀測性：
  - 事件化記錄驗證/套用與失敗原因；報表可觀察轉換率與折扣成本。
- 安全：
  - 速率限制；管理端權限細分；券碼生成避免可預測序列。

1. 風險與緩解
- 疊加複雜導致錯算 → 制定固定計算順序與清晰 stack_rule，並建立單元測試集合。
- 大量試碼造成壓力 → API 限流與 Bot 防護；錯誤回覆不洩露存在與否細節。
- 濫用補償券 → 綁定用戶與短效期；審計必須。

1. 未來擴充
- 類型：買 X 送 Y、第二件 N 折、類別限定滿額贈。
- 規則引擎：以 DSL 或規則樹視覺化配置。
- A/B 測試：針對券門檻/文案對轉換影響做實驗。
- 多語系文案與地區性稅務/運費規則差異支援。
