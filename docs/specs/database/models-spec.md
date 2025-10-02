# 資料庫模型規格總覽（Models Spec Overview）

版本：v1.0
狀態：初版（MVP 匯總）
最後更新：2025-10-03

目的（Purpose）
- 根據既有功能規格，彙整跨模組的資料表設計、欄位、關聯、索引與快照設計，作為工程與資料治理的單一真實來源（SSOT）。
- 涵蓋 Mall（商城）、Dine-in（內用）、Reservations（訂位）、Discounts/Coupons（促銷）、Combos（套餐）、Finance（財務對帳）、Customer（顧客資料與偏好）等核心實體。

範圍（Scope）
- 定義資料表與欄位（型別/限制/列舉）、關聯（1:N、N:M）、關鍵索引與唯一性、快照（snapshot）欄位策略。
- 不含遷移腳本與實際 ORM 實作；實作時請依照各模組規格書與此文件保持一致。

命名與通用欄位（Conventions）
- 主鍵：id BIGINT AUTO_INCREMENT。
- 外鍵：<entity>_id。
- 金額：以整數分（cents）儲存的整數欄位（INT/BIGINT），避免浮點誤差；必要時以 DECIMAL(12,2) 表示，但以整數分優先。
- JSON：使用 json/longtext（取決於資料庫），保存快照與彈性欄位，並盡量提供關鍵索引以利查詢。
- 審計：created_at、updated_at；需要時增加 created_by、updated_by。

目錄（Modules）
- Customer 與偏好
- Ingredients 字典與關聯
- Products/SKUs 與 Mall 購物流
- Coupons 與 Discount Campaigns
- Combos（套餐）
- Dine-in（內用）
- Reservations（預約）
- Finance/Reporting（支付、退款、撥款對帳）
- Customer Service（工單）（摘要）

—

1) Customer 與偏好（參考 guides/customer/*.md）
- users：
  - id, name, email unique nullable, phone nullable, password hash nullable
  - birthday date nullable, timezone string nullable
  - birthday_marketing_opt_in boolean default false
  - birthday_verified_at datetime nullable, last_birthday_reward_at datetime nullable
  - tier enum{'basic','silver','gold','vip'} default 'basic'
  - tags json（陣列字串）
  - created_at, updated_at, metadata json
  - 索引：email unique, phone index, tier index, birthday index
- addresses：
  - id, user_id FK users, name, phone, line1, line2 nullable, city, region, postal_code, country, is_default bool
  - created_at, updated_at
  - 索引：user_id, is_default
- user_allergen_ingredients（pivot）：user_id, ingredient_id, created_at
  - 複合唯一：(user_id, ingredient_id)
- user_disliked_ingredients（pivot）：user_id, ingredient_id, created_at
  - 複合唯一：(user_id, ingredient_id)

2) Ingredients 字典（參考 docs/specs/database/ingredients-database.md）
- ingredients：
  - id, code unique, name, aliases json, allergen_groups json（如 ['peanut','milk']）, may_contain json, status enum{'active','archived'}
  - created_at, updated_at
- ingredient_categories（選用）：id, name, parent_id nullable, created_at

3) Products / Mall（參考 guides/mall-spec.md）
- categories：id, name, slug unique, parent_id nullable, created_at
- products：
  - id, name, slug unique, description, status enum{'draft','active','archived'}
  - category_id FK categories nullable, media json, metadata json
  - created_at, updated_at
- product_skus：
  - id, product_id FK, sku code unique, name, price_cents INT, compare_at_price_cents INT nullable
  - tax_class enum{'standard','reduced','zero'} default 'standard', status enum{'active','archived'}
  - attributes json（份量/口味等），created_at, updated_at
- product_ingredients（pivot）：product_id, ingredient_id, relation enum{'contains','may_contain'} default 'contains'
  - 複合唯一：(product_id, ingredient_id, relation)
- carts：
  - id, user_id nullable, channel enum{'web','dine-in'} default 'web'
  - created_at, updated_at, metadata json
- cart_items：
  - id, cart_id FK, product_id, sku_id nullable, qty INT, price_cents, name snapshot, options json, allergens json
  - created_at, updated_at
- orders：
  - id, user_id nullable, order_no unique, channel enum{'web','dine-in'} default 'web', status enum{'pending','paid','fulfilled','shipped','delivered','completed','cancelled'}
  - subtotal_cents INT, discount_total_cents INT, shipping_cents INT nullable, tax_total_cents INT, total_cents INT
  - currency char(3) default 'TWD'
  - snapshot json（pricing breakdown、ingredients/allergens 彙整、稅率、活動/券來源）
  - shipping_address json, billing_address json, notes, created_at, updated_at
  - 索引：user_id, channel, status, created_at
- order_items：
  - id, order_id FK, type enum{'sku','combo'} default 'sku'
  - product_id, sku_id nullable, name, qty, price_cents, amount_cents, options json, allergens json, snapshot json
  - created_at, updated_at
- shipments：
  - id, order_id FK, provider, tracking_no, status enum{'pending','shipped','delivered'}
  - shipped_at nullable, delivered_at nullable, metadata json
  - 索引：order_id, tracking_no

4) Coupons 與 Discount Campaigns（參考 guides/coupon/coupon-spec.md、guides/discounts/discount-campaign-spec.md、guides/discounts/birthday-discount-spec.md）
- coupons：
  - id, code unique, type enum{'amount','percent','free_shipping','gift','birthday'}
  - amount_cents INT nullable, percent INT nullable, percent_cap_cents INT nullable
  - channels json, scope json（包含/排除 SKU/分類）、audience json、schedule json
  - usage_limit_per_user INT nullable, usage_limit_total INT nullable
  - status enum{'draft','active','paused','archived'}, metadata json
  - created_at, updated_at
- coupon_redemptions：
  - id, coupon_id FK, user_id nullable, order_id nullable, redeemed_at, amount_cents INT
  - 索引：coupon_id, user_id, order_id
- discount_campaigns：
  - id, name, type enum{'order_threshold','item_quantity','bundle','addon','item_price','happy_hour','tier_price'}
  - channels json, scope json, audience json, schedule json
  - rule json, stacking json, priority INT default 100, status enum{'draft','active','paused','archived'}
  - metadata json, created_at, updated_at
- discount_campaign_logs：id, campaign_id, order_id nullable, user_id nullable, matched_payload json, discounted_amount_cents INT, created_at

5) Combos（套餐）（參考 guides/combos/combo-spec.md）
- combos：id, name, code unique, description, channel json, status enum{'draft','active','archived'},
  - pricing_type enum{'fixed','computed'}, fixed_price_cents INT nullable, computed_rule json,
  - schedule json, audience json, stacking json, scope json nullable, metadata json, created_at, updated_at
- combo_items：id, combo_id FK, slot_code, name, min_qty INT, max_qty INT, is_required bool, selection_mode enum{'single','multiple'}
- combo_item_options：id, combo_item_id FK, product_id nullable, sku_id nullable, label, extra_price_cents INT default 0, is_default bool, attributes json
- combo_constraints（可選）：id, combo_id FK, expression json

6) Dine-in（內用）（參考 guides/dine-in/dine-in-spec.md）
- areas：id, name, display_order INT, is_active bool, created_at
- tables：id, area_id FK, code unique, seats INT, status enum{'idle','occupied','cleaning','reserved'}, attributes json, created_at
- dine_sessions：id, table_id FK, started_at, ended_at nullable, party_size INT, waiter_id nullable, status enum{'seated','ordering','serving','closed','abandoned'}, metadata json
- dine_orders：id, session_id FK, channel enum{'qr','staff'}, note, subtotal_cents INT, service_fee_cents INT, discount_total_cents INT, tax_total_cents INT, total_cents INT, status enum{'open','settled','void'}, snapshot json, created_at, updated_at
- dine_order_items：id, order_id FK, product_id, sku_id nullable, name, price_cents, qty INT, amount_cents INT, options json, allergens json, status enum{'pending','in_kitchen','ready','served','void'}
- dine_payments：id, order_id FK, method enum{'cash','card','line-pay','apple-pay','coupon'}, amount_cents INT, paid_at, reference, metadata json
- table_events：id, table_id FK, type enum{'seat','move','merge','split','close'}, session_id FK, payload json, created_at

7) Reservations（預約）（參考 guides/reservations/reservation-spec.md）
- reservation_calendars：id, location_id nullable, name, timezone, business_days json, lead_time_min INT, cutoff_minutes INT, created_at
- reservation_timeslots：id, calendar_id FK, date, time, capacity_total INT, capacity_held INT, capacity_confirmed INT, overbook_limit INT nullable, metadata json
- reservations：id, user_id nullable, calendar_id FK, timeslot_id nullable, date, time, party_size INT, name, phone, email nullable, notes, status enum{'pending','held','confirmed','checked_in','cancelled','no_show'}, hold_expires_at nullable, source enum{'web','app','phone','walk-in'}, table_preference json, allergens json, created_at, updated_at, metadata json
- reservation_tables：id, reservation_id FK, table_id FK, assigned_at
- reservation_deposits：id, reservation_id FK, amount_cents INT, currency char(3), status enum{'authorized','captured','refunded','void'}, provider enum{'cash','card','line-pay','apple-pay'}, reference, created_at
- reservation_blackouts：id, calendar_id FK, date_start, date_end, reason, created_at
- reservation_waitlists：id, calendar_id FK, date, time, party_size INT, name, phone, notes, status enum{'active','notified','converted','cancelled'}, created_at

8) Finance / Reporting（參考 guides/backstage/financial-reporting-spec.md）
- payments：id, order_id FK, method enum{'card','line-pay','apple-pay','cash','cod'}, amount_cents INT, fee_cents INT nullable, paid_at, reference unique, metadata json
- refunds：id, order_id FK nullable, payment_id FK nullable, amount_cents INT, tax_refund_cents INT nullable, reason, refunded_at, reference unique, metadata json
- taxes：id, order_id FK nullable, dine_order_id FK nullable, tax_base_cents INT, tax_amount_cents INT, tax_rate decimal(5,2), breakdown json, created_at
- fees（可選）：id, order_id FK nullable, payment_id FK nullable, provider, model json（固定/百分比）, amount_cents INT, created_at
- payouts：id, provider, period_start, period_end, paid_at, amount_cents INT, fee_cents INT, reference unique, statement_url, metadata json
- payout_items：id, payout_id FK, payment_reference, gross_cents INT, fee_cents INT, net_cents INT, created_at
- finance_adjustments（可選）：id, type, amount_cents INT, reason, created_by, approved_by nullable, created_at
- 索引建議：payments.reference unique、refunds.reference unique、payouts.reference unique；payout_items(payout_id), payments(order_id,paid_at)

9) Customer Service（客服）（參考 guides/customer/customer-service-spec.md；摘要）
- tickets：id, user_id nullable, order_id nullable, category enum{'delay','missing','allergy','temperature','refund','other'}, priority enum{'low','normal','high','urgent'}, status enum{'open','in_progress','waiting','resolved','closed'}, title, content, channel enum{'web','line','phone','email'}, sla_due_at nullable, created_at, updated_at, metadata json
- ticket_replies：id, ticket_id FK, user_id/staff_id nullable, message, attachments json, created_at
- ticket_tags（pivot）：ticket_id, tag, created_at

關聯圖（ER 概要，文字版）
- users 1:N orders, 1:N reservations, 1:N tickets；N:M ingredients（allergen/dislike）
- products 1:N skus；N:M ingredients；orders 1:N order_items；order_items → product/sku
- carts 1:N cart_items → product/sku
- orders 1:N payments, 1:N shipments, 1:N refunds；orders 可與 coupons/discount_campaign_logs 關聯
- combos 與 order_items（type='combo'）以 snapshot 保存當下選擇
- dine_sessions 1:N dine_orders 1:N dine_order_items；dine_orders 1:N dine_payments
- reservations 可在 check-in 時對接 dine_sessions（reservation_id 於 dine_sessions.metadata 或欄位延伸）
- payouts 1:N payout_items → payments/refunds by reference

快照與稅務（Snapshot & Tax）
- snapshot.pricing：分層保存折扣活動、優惠券、服務費、稅金等分解，為報表唯一真實來源。
- 稅務還原：退款需按原稅率計算還原稅額；稅務明細建議以 taxes 表保存。

索引與效能（Indexing & Performance）
- 高頻查詢：orders(created_at, channel, status)、payments(paid_at, method)、dine_orders(session_id, status)、reservations(calendar_id, date, status)。
- 全文/部分索引：products.slug unique、coupons.code unique、tables.code unique、payouts.reference unique。
- JSON Virtual/Functional Index（資料庫支援下）可針對 snapshot->'$.pricing.total' 或 channels/audience 提供查詢優化。

資料一致性與約束（Integrity）
- 外鍵採用延遲或軟刪除策略以利歷史保留；刪除產品/食材時保留歷史快照。
- 金額欄位以整數分為準；所有計價遵循折扣活動規格書的順序：單品/等級價 → 套餐 → 活動（滿件/滿額/組合/加價購）→ 優惠券 → 服務費 → 稅。

交叉連結（Cross References）
- Mall：docs/guides/mall-spec.md
- Dine-in：docs/guides/dine-in/dine-in-spec.md
- Reservations：docs/guides/reservations/reservation-spec.md
- Coupons：docs/guides/coupon/coupon-spec.md
- Discount Campaigns：docs/guides/discounts/discount-campaign-spec.md
- Birthday Discount：docs/guides/discounts/birthday-discount-spec.md
- Combos：docs/guides/combos/combo-spec.md
- Ingredients DB：docs/specs/database/ingredients-database.md
- Finance Reporting：docs/guides/backstage/financial-reporting-spec.md
- Customer Service：docs/guides/customer/customer-service-spec.md

備註（Notes）
- 本文件為匯總性參考，實作時若各模組規格更新，請同步更新本文件並維持欄位名稱一致。
