# 套餐規格書（Combo/Set Spec)

版本：v1.0
狀態：初版（MVP）
最後更新：2025-10-03

1. 目的（Purpose）
- 定義「套餐（Combo/Set）」在台南小吃商城與內用環境中的一致資料模型、定價與業務規則，支援單點組合、雙人/家庭餐、A/B 配菜、可換購與差價。
- 與商品（Products/SKUs）、折扣活動（Campaigns）、優惠券（Coupons）、食材與過敏避險、內用（Dine-in）流程一致整合。

1. 範圍（Scope）
- 涵蓋：套餐資料結構、組成項目與可替換項、定價與加價、折扣疊加順序、過敏/不吃避險、前後台操作、API 與事件、QA 與 NFR。
- 不含：動態演算法自動湊組（另立文件），供應商原料與 BOM 成本展開（另立文件）。

1. 名詞定義（Terms）
- 套餐（Combo/Set）：由多個商品/選項組合成一個可售賣方案，具有固定或彈性定價。
- 套餐項目（Combo Item）：套餐內的一個槽位（Slot），可綁定一或多個允許選擇的 SKU 類別或列表。
- 可替換（Substitution）：顧客可在指定選項間互換，可能含加價差。
- 固定價（Fixed Price）：整套固定售價，不隨組合內單品定價變動；可設定上限差額。
- 彈性價（Computed Price）：以單品小計加總再套用組合折扣（如 9 折）、或「單品總價-固定減免」。

1. 角色與權限（MVP）
- 顧客：瀏覽、配置套餐選項、加入購物車/點餐、結帳。
- 會員：同上，並可儲存常用配置。
- 後台管理員：建立/編輯套餐、管理可替換清單、定價、檔期與通路、報表。

1. 資料模型（建議）
- combos：
  - id, name, code unique, description, cover_image, channel json(['web','dine-in']), status enum{'draft','active','archived'}
  - pricing_type enum{'fixed','computed'}
  - fixed_price decimal nullable（pricing_type=fixed 時必填）
  - computed_rule json（如 {"mode":"percent_off","value":10} 或 {"mode":"amount_off","value":50}）
  - schedule json（start_at, end_at, days_of_week[], time_ranges[]）
  - audience json（tiers[], tags[] 等；參考 customer-spec.md）
  - stacking json（allow_with_coupons bool, allow_with_campaigns bool, priority int, max_discount_per_order）
  - scope json（適用門市/地區；未來）
  - metadata json，created_at, updated_at
- combo_items：
  - id, combo_id, slot_code（主食/配菜/湯品 等）, name, min_qty, max_qty, is_required bool default true, selection_mode enum{'single','multiple'}
- combo_item_options：
  - id, combo_item_id, product_id nullable, sku_id nullable, label, extra_price decimal default 0, is_default bool, attributes json（辣度/去蔥等）
  - 說明：option 與實際售賣 SKU 綁定，extra_price 表示選此選項需加價。
- combo_constraints（可選）：
  - id, combo_id, expression json/DSL（如「牛肉湯與蚵仔煎不可同時超過 1 份」、「每單限 1 套」等）

關聯與快照：
- 購物車/訂單：
  - order_items 若為套餐，type='combo' 並於 snapshot.combos 保存：combo_id, pricing_type, fixed_price/computed_rule、各 slot 的實際選擇與 extra_price、以及當下 SKU 標價與 ingredients 快照。
- 食材與過敏：
  - 將各 slot 的實選 SKU 之 ingredients 與 allergen groups 彙整；若任一命中顧客過敏群組 → 強提醒；命中不吃 → 次提醒（參考 ingredients-usage-spec.md）。

1. 定價與疊加（Mall & Dine-in 一致）
- 定價順序（建議，與折扣活動規格書一致）：
  1) 單品特價/等級價（先於 SKU 層面生效，computed 型須用“先特價再計算”或“先計算再特價”的策略，預設先特價）
  2) 套餐計價（fixed 或 computed 折抵）
  3) 活動：組合價/滿件/滿額（discount-campaign-spec）
  4) 優惠券（coupon-spec）
  5) 服務費（若為內用）
  6) 稅金
- Fixed Price：
  - 基準價 = fixed_price + 所有被選 option 的 extra_price（若選項可加價）。
  - 如設定「單品總價上限」：若單品原價合計 < fixed_price，仍以 fixed_price；若 > 上限，取上限（可選）。
- Computed Price：
  - 基準價 = Σ(選中 SKU 的現價) + Σ(extra_price)；再按 computed_rule 處理（percent_off 或 amount_off）。
- 疊加策略：
  - 套餐折抵通常視為「前置組合價」；是否允許與活動/券疊加由 stacking 設定控制。
  - 不得導致任一 SKU 實付為負；訂單總額截斷為 ≥ 0。

1. 前台/內用操作（UX 概要）
- 商品詳情頁：若為套餐型商品，展示槽位（Slot）清單與可選項；即時顯示價差與小計。
- 過敏提示：每變更選項即重新比對 ingredients；命中強提醒須顯示且在結帳需確認。
- 內用點餐：QR 頁以相同邏輯配置與計價；KDS 與廚房單需顯示拆分後的項目與備註。

1. 後台（Filament）
- 列表：名稱、狀態、通路、檔期、定價類型、是否允許疊加。
- 建立/編輯：
  - 基本：名稱、代碼、說明、通路、檔期、受眾。
  - 定價：fixed_price 或 computed_rule；選擇疊加策略與優先級。
  - 組成：新增 slot，設定 min/max、single/multiple；為 slot 加入可選 SKU 與 extra_price、預設值。
  - 限制：每人/每單限購、互斥條件。
  - 預覽：輸入模擬選擇，顯示最終價格與過敏彙整。

1. API 與事件（參考）
- API：
  - GET  /api/combos/active?channel=web
  - GET  /api/combos/{id}
  - POST /api/cart/add-combo {combo_id, selections: [{slot_code, sku_id, qty, options, notes}]}
  - POST /api/cart/price — 回傳 pricing breakdown，含 combo 折抵與 allergens 彙整結果
- 事件：
  - ComboConfigured（combo_id, selections, price）
  - ComboAddedToCart（combo_id, cart_id）
  - ComboPriced（combo_id, breakdown）

1. 表單與驗證（建議）
- 前台：
  - 每個必填 slot 必須至少選滿 min_qty；不得超過 max_qty。
  - 可替換項目需在允許列表內；加價為非負數；備註長度 <= 100。
- 後台：
  - fixed/computed 二選一；computed 百分比 0..100；amount_off ≥ 0。
  - slot min/max 合法，multiple 時需定義 max_qty。
  - option 需指定 product 或 sku；extra_price ≥ 0。

1. 過敏與食材整合
- 彙整邏輯：
  - 將 selections 中實際選中的 SKU 的 ingredients 與 allergen groups 去重合併。
  - may_contain 與含量不明亦需列入提示。
- 快照：
  - order_item.snapshot.ingredients 與 allergens 保存彙整結果，以供客服與廚房單顯示。

1. QA 驗收標準
- 能建立至少一個 fixed 與一個 computed 套餐；前台/內用可正確配置、計價與加入購物車/點餐。
- 疊加：依設定可與活動與優惠券併用或不併用；價格分解（breakdown）正確且不為負。
- 過敏：選項變更即時提示；結帳需確認強提醒；訂單快照含正確 ingredients/allergens。
- 後台：可設定 slot/option 與加價；限制條件與預覽可運作。

1. 非功能性需求（NFR）
- 效能：
  - 套餐計價 P95 < 120ms（5 slot、每 slot 10 個選項下）。
- 可用性：
  - 行動優先配置 UI；價差、小計與過敏提示即時、清晰。
- 可觀測性：
  - 計價與選擇事件化；可分析最常見配置與加價接受度。
- 安全：
  - 僅 Admin 可發佈；前端僅接受後端計算結果。

1. 風險與緩解
- 規則衝突與疊加過度讓利 → 優先級與上限、模擬器與雙人覆核。
- 過敏資訊遺漏 → 強化選項標示、變更即提示、訂單快照保留。
- KDS/廚房單可讀性 → 拆分顯示 slot 與最終選項、清楚備註與過敏警示。

交叉參考：
- 商城總體規格書：docs/guides/mall-spec.md
- 食材使用規格書：docs/guides/ingredients-usage-spec.md
- 優惠券規格書：docs/guides/coupon/coupon-spec.md
- 折扣活動規格書：docs/guides/discounts/discount-campaign-spec.md
- 內用規格書：docs/guides/dine-in/dine-in-spec.md
