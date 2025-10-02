# 折扣活動規格書（Discount Campaign Spec）

版本：v1.0
狀態：初版（MVP）
最後更新：2025-10-03

1. 目的（Purpose）
- 建立「折扣活動（Campaign）」在台南小吃商城的標準定義、計價順序與系統整合，支援多元活動型態（滿額折、滿件折、加價購、組合價、時段價、會員等級價等），與「優惠券（Coupon）」明確區分與疊加規則。
- 與商城（mall-spec）、顧客資料與分眾（customer-spec）、食材字典與使用（ingredients-database / ingredients-usage-spec）、內用（dine-in-spec）、預約（reservations）與後台（backstage-spec）一致整合。

1. 範圍（Scope）
- 涵蓋：活動類型、資料模型、適用範圍（全站/分類/商品/SKU）、客群與分眾、時效與檔期、併用與優先級、門市與通路限制（商城/內用/外帶/外送）、計價與稅務順序、後台操作、API/事件、驗收與 NFR。
- 不含：聯名點數、廣告投放邏輯、第三方 DMP 整合（另立文件）。

1. 名詞定義
- 折扣活動（Campaign）：由商家主動設定，符合條件自動套用的促銷規則（不需輸入代碼）。
- 優惠券（Coupon）：顧客持有並主動兌換/輸入代碼才生效的優惠。參見 docs/guides/coupon/coupon-spec.md。
- 檔期（Schedule）：活動的生效起迄與特定時段/星期限制（如午餐時段、週末）。
- 分眾（Segment）：以條件（等級、標籤、歷史行為）圈選的顧客群。
- 疊加（Stacking）：同筆訂單中多個活動/優惠的同時生效與順序規則。

1. 活動類型（MVP）
- 滿額折（Order Threshold）：
  - 滿 X 金額折 Y 元；或打 Z 折（例：滿 500 折 50、滿 800 9 折）。
  - 階梯式：滿 500 折 50；滿 1000 折 120（取最高級距）。
- 滿件折（Item Quantity Threshold）：
  - 買 N 件享 M 折扣；或第 N 件半價。
- 組合價/搭配價（Bundle Pricing）：
  - 指定 A+B 固定組合價（例：鹹粥+碗粿 $99）。
- 加價購（Add-on）：
  - 購買 A 後可加價 Y 元購 B（限 1 份或多份）。
- 單品特價（Item Price Override）：
  - 指定 SKU 段期間特價（例：牛肉湯週末 $85）。
- 時段價（Happy Hour / 時間窗）：
  - 指定時段全品或特定品類折扣。
- 會員等級價（Tier Pricing）：
  - VIP 9 折、Gold 95 折，與一般價共存。

1. 適用範圍與限制
- 通路（Channel）：web 商城、內用（dine-in）、外帶、外送，可分別開關與各自價規。
- 產品範圍：全站/分類/商品/SKU；支援黑名單排除（如特別款）。
- 客群/分眾：
  - 會員等級（basic/silver/gold/vip）、標籤（customer-spec.md 定義）、是否新戶、近 30 日無購買等。
- 地域/門市：單店/多店；門市自定額外加碼（未來）。

1. 疊加與優先級（與優惠券關係）
- 計價順序（建議，與 dine-in/mall 一致）：
  1) 單品特價/等級價 →
  2) 組合價/加價購 →
  3) 滿件折 →
  4) 滿額折（活動）→
  5) 優惠券（Coupon）→
  6) 服務費（若適用，dine-in）→
  7) 稅金（依當地規則）。
- 疊加原則：
  - 同層級取其一（最佳利益）或按優先序（priority）單一生效。
  - 異層級可疊加，除非活動設置「不允許與券疊加」。
- 導致價格為負的情況需截斷為 0；單一活動折抵上限需可設定。

1. 資料模型（建議）
- discount_campaigns：
  - id, name, type enum{'order_threshold','item_quantity','bundle','addon','item_price','happy_hour','tier_price'}
  - channels json（['web','dine-in']）
  - scope json（all / categories[] / products[] / skus[]，含排除 excludes[]）
  - audience json（tiers[], tags[], is_new_customer, last_purchase_days_gt 等）
  - schedule json（start_at, end_at, days_of_week[], time_ranges[]）
  - rule json（依 type：threshold/amount/percent/steps、bundle 組合、addon 條件、tier 折扣）
  - stacking json（allow_with_coupons bool, same_level_strategy{'best_price','first_match'}, max_discount_per_order）
  - priority int default 100（數字小優先）
  - status enum{'draft','active','paused','archived'}
  - metadata json，created_at, updated_at
- discount_campaign_segments（選擇性）：campaign_id, expression（DSL/JSON）
- discount_campaign_logs：id, campaign_id, order_id nullable, user_id nullable, matched_payload json, discounted_amount, created_at
- 若走既有推薦/分眾系統，可重用 users.tags 與 tier（見 customer-spec.md）。

1. 計算與結帳流程（Mall & Dine-in）
- 購物車/開單時計算：
  - 匹配通路/時間窗 → 過濾符合商品 → 套用各層級規則。
  - 單品級（item_price/tier_price）先行覆寫/折扣；再處理組合與滿件；最後滿額。
- 結帳避險整合：
  - 價格變動不影響 ingredients 過敏/不吃提醒流程；提醒依 guides/ingredients-usage-spec.md。
- 內用：
  - 在 dine_orders 內保留計算快照 snapshot.pricing，記錄每層折抵來源與金額。

1. 後台（Filament）操作
- 列表：可依名稱、狀態、通路、檔期、類型、優先級過濾；顯示當前是否生效。
- 建立/編輯：
  - 基本：名稱、狀態、通路、優先級。
  - 檔期：起迄日時、星期、時段。
  - 範圍：全站或選擇商品/分類，並可排除清單。
  - 客群：選擇會員等級、標籤、是否新客等。
  - 規則：依類型提供對應表單（例如階梯門檻、組合清單、加價購價）。
  - 疊加：是否允許與優惠券併用、同層策略、單筆折抵上限。
- 模擬器：輸入模擬購物車與顧客屬性，顯示最終價格與每層折抵（QA 用）。

1. API 與事件（參考）
- API：
  - GET /api/discounts/active?channel=web
  - POST /api/cart/price — 請求體含 cart items、user、channel，回傳含 pricing breakdown。
- 事件：
  - CampaignMatched（campaign_id, amount, scope）
  - CampaignApplied（campaign_id, order_id, breakdown）
  - CampaignExceededLimit（campaign_id, reason）

1. 表單與驗證
- 規則數值需為正；百分比 0–100；門檻階梯級距需有序且不重疊。
- 檔期起訖需有效；時段不可交疊；通路至少一項。
- 範圍與排除不可同時包含同一 SKU；分眾條件語義需明確。

1. QA 驗收標準
- 可建立至少五種活動類型並於模擬器得到正確價格。
- 疊加與優先級符合「計價順序」；與優惠券併用策略可切換並反映計算。
- 內用訂單能保留 pricing snapshot；餐期結帳與拆單不破壞折扣總額守恆（允許 ±$1 尾差規則）。
- 不論客群/通路/時段條件是否匹配，系統皆能明確解釋「為何未生效」。

1. 非功能性需求（NFR）
- 效能：
  - 定價計算 P95 < 120ms（10 個活動、50 行項目下）；可使用預編譯規則或快取。
- 可用性：
  - 後台規則表單清晰、可預覽與模擬；支持草稿與自動檔期切換。
- 可觀測性：
  - 以事件與 logs 記錄匹配與折抵；可導出分析活動成效（轉換/折損/毛利）。
- 安全：
  - 僅 Admin 能建立/發布；審計規則變更；前端僅接受後端計算結果。

1. 風險與緩解
- 規則衝突導致價格異常 → 優先級與同層策略、模擬器與風控上限。
- 檔期設定錯誤 → 預覽與雙人覆核流程；上線提醒與自動回滾。
- 疊加造成過度讓利 → 上限與告警（單日折損門檻）。

1. 未來擴充
- AB 測試與多變量定價；學習式最佳化。
- 地理圍欄與天氣價（雨天/高溫促銷）。
- 與 Reservations 動態定價與候位整合（離峰加碼）。

參考與交叉文件：
- 商城總體規格書：docs/guides/mall-spec.md
- 優惠券規格書：docs/guides/coupon/coupon-spec.md
- 客戶規格書：docs/guides/customer-spec.md
- 食材使用規格書：docs/guides/ingredients-usage-spec.md
- 內用規格書：docs/guides/dine-in/dine-in-spec.md
