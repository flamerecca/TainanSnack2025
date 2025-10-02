# API 技術規格（API Technical Specification）

版本：v1.0
狀態：初版（MVP）
最後更新：2025-10-03

1. 目的（Purpose）
- 定義台南小吃商城的後端 HTTP API 規範，統一版本控管、授權、錯誤結構、分頁/篩選、速率限制與端點約定。
- 與既有功能與資料庫規格保持一致（Mall、Dine-in、Reservations、Coupons/Discounts、Combos、Customer、Finance/Reporting、Customer Service）。

1. 範圍（Scope）
- 涵蓋：RESTful JSON API 規範、版本與媒體型別、認證與授權、通用查詢參數、回應格式、錯誤格式、Webhooks、事件與可觀測性、NFR 與安全性。
- 不含：第三方金流/物流外部 API 詳規；不含前端 SDK（另行規劃）。

1. 基本約定（Conventions）
- Base URL：依環境設定（使用 `APP_URL`），例如：https://api.example.com
- 路徑前綴：/api（框架預設）
- 版本控管：透過 Accept 媒體型別版號與 /v1 前綴並存。
  - Header：`Accept: application/vnd.tainansnack.v1+json`
  - 過渡期允許：`/api/v1/...` 與 `Accept: application/json`
- 資料格式：請求與回應皆使用 `application/json; charset=utf-8`。
- 時間：ISO 8601（UTC 優先），例如 `2025-10-03T05:17:00Z`。
- 金額：整數分（cents）。欄位命名以 `_cents` 結尾。
- 枚舉：文檔中使用之 enum 值需與資料庫與規格一致。

1. 認證與授權（AuthZ）
- 認證：
  - 使用者端：使用 Laravel Sanctum。
    - Header：`Authorization: Bearer <token>`
  - 後台/機器對機器：使用 API Key 搭配 IP 白名單。
- 授權：
  - 依 Policies/Gates 控制資源操作；對 PII 權限（view_pii）額外檢查。
- CSRF：API 為無狀態設計，僅前端表單需 CSRF（由前端處理）。
- 速率限制（Rate Limit）：
  - 預設：`X-RateLimit-Limit`、`X-RateLimit-Remaining`、`Retry-After` 標頭。
  - 公開端點 60 req/min；認證端點 600 req/min（可環境調整）。
- 冪等性（Idempotency）：
  - 建議對支付/建立訂單等關鍵操作傳送 `Idempotency-Key`（UUID）。伺服器應保存 24h 內相同 key 的結果。

1. 分頁、排序、篩選（Query）
- 分頁（預設 Cursor）：
  - 參數：`cursor=<token>&limit=50`；回應：`links.next`, `links.prev`, `meta.next_cursor`。
  - 傳統分頁（可選）：`page`、`per_page`；回應含 `meta.total`、`meta.current_page`。
- 排序：`sort=created_at` 或 `sort=-created_at`（負號代表 DESC）。
- 篩選：以明確欄位為鍵，支援多值陣列。如 `status[]=paid&status[]=shipped`、`date_from`、`date_to`、`channel=web`。

1. 錯誤與驗證（Errors）
- 狀態碼語義：
  - 200/201/202 成功類；204 無內容；400/422 驗證錯誤；401 未認證；403 禁止；404 未找到；409 衝突；429 超限；500 伺服器錯誤。
- 通用錯誤結構：
```
{
  "error": {
    "code": "validation_error",
    "message": "The given data was invalid.",
    "details": {
      "field": ["message1", "message2"]
    },
    "request_id": "req_abc123",
    "trace_id": "..." // 可選
  }
}
```
- 驗證錯誤（422）以 `details` 鍵回傳欄位對應訊息。

1. 通用資源（Resources & Endpoints，MVP）

7.1 健康檢查 / 設定
- GET `/api/health` → {status:"ok", time, version}
- GET `/api/config/public` → 公開設定（如通路開關、規則說明）。

7.2 認證/會員（Customer）
- POST `/api/auth/register` {name, email, phone?, password}
- POST `/api/auth/login` {email/phone, password}
- POST `/api/auth/logout`
- GET  `/api/me` → 個人資料與摘要（tier、tags、addresses）
- PUT  `/api/me` {name, phone, timezone, ...}
- GET  `/api/me/addresses`
- POST `/api/me/addresses`
- PUT  `/api/me/addresses/{id}`
- DELETE `/api/me/addresses/{id}`
- GET  `/api/me/preferences` → {allergens:[], dislikes:[]}
- PUT  `/api/me/preferences` → 更新偏好（參考 ingredients-usage-spec）
- 生日：見 `guides/discounts/birthday-discount-spec.md`：
  - GET `/api/me/birthday`
  - PUT `/api/me/birthday`

7.3 食材與商品（Ingredients, Products/SKUs）
- GET `/api/ingredients?search=...`
- GET `/api/products?category=...&sort=-created_at`
- GET `/api/products/{slug}`
- GET `/api/skus/{id}`

7.4 套餐（Combos）
- GET `/api/combos/active?channel=web`
- GET `/api/combos/{id}`

7.5 購物車與定價（Cart & Pricing）
- GET  `/api/cart` → 取得當前購物車
- POST `/api/cart/items` {product_id, sku_id?, qty, options}
- PUT  `/api/cart/items/{id}` {qty, options}
- DELETE `/api/cart/items/{id}`
- POST `/api/cart/apply-coupon` {code}
- DELETE `/api/cart/coupons/{code}`
- POST `/api/cart/price` {items, user?, channel} → 回傳 pricing breakdown（見 discounts 規格）

7.6 訂單與配送/支付（Orders, Shipments, Payments）
- POST `/api/orders` {cart_id 或 items[], addresses, notes}（帶 `Idempotency-Key`）
- GET  `/api/orders`（分頁/篩選：status、date_from/to）
- GET  `/api/orders/{order_no}`
- POST `/api/orders/{order_no}/pay` {method, nonce/reference}
- GET  `/api/orders/{order_no}/shipments`
- POST `/api/orders/{order_no}/cancel`

7.7 折扣活動與優惠券（Discount Campaigns & Coupons）
- GET `/api/discounts/active?channel=web`
- POST `/api/coupons/validate` {code, cart_context}

7.8 內用（Dine-in）
- POST `/api/dine/sessions` {table_id, party_size}
- POST `/api/dine/sessions/{id}/orders`
- POST `/api/dine/orders/{id}/items`
- PUT  `/api/dine/items/{id}/status` {ready|served|void}
- POST `/api/dine/orders/{id}/merge`
- POST `/api/dine/orders/{id}/split`
- POST `/api/dine/orders/{id}/payments`
- POST `/api/dine/sessions/{id}/close`

7.9 預約（Reservations）
- GET  `/api/reservations/availability?date=YYYY-MM-DD&party_size=4`
- POST `/api/reservations/hold` {date,time,party_size}
- POST `/api/reservations/confirm` {reservation_id, contact, deposit?}
- POST `/api/reservations/{id}/cancel`
- POST `/api/reservations/{id}/check-in`

7.10 客服（Customer Service / Tickets）
- POST `/api/tickets` {subject, description, category, channel, contact, order_no?}
- GET  `/api/tickets/{id}`
- POST `/api/tickets/{id}/reply` {body, attachments[], internal?}
- PUT  `/api/tickets/{id}/assign` {assignee_id}（需權限）
- PUT  `/api/tickets/{id}/status` {status}

1. 回應結構（Response Shapes）
- 單筆：
```
{
  "data": { /* resource fields */ },
  "meta": { /* 可選：版本、生成時間 */ }
}
```
- 多筆列表（含分頁）：
```
{
  "data": [ {..}, {..} ],
  "links": { "next": "...", "prev": "..." },
  "meta": { "count": 50, "next_cursor": "..." }
}
```
- 定價分解（pricing breakdown 摘要，詳見 discounts/combos 規格）：
```
{
  "data": {
    "subtotal_cents": 12345,
    "discounts": [
      {"source":"tier_price","amount_cents":-300},
      {"source":"bundle","amount_cents":-200},
      {"source":"order_threshold","amount_cents":-100}
    ],
    "coupon_cents": -100,
    "service_fee_cents": 0,
    "tax_total_cents": 500,
    "total_cents": 12245,
    "items": [ {"sku_id":1, "qty":2, "amount_cents": 8000, "allergens": ["peanut"]} ]
  }
}
```

1. 安全（Security）
- 僅於後端程式中透過 `config()` 讀取環境差異，不在代碼中直接使用 `env()`（參考 Laravel 12 規則）。
- PII 遮罩：電話/Email/地址等僅在具備權限時回傳完整；否則回傳遮罩。
- 上傳：採用簽名 URL 直傳（若支援），驗證 MIME/大小白名單；病毒掃描（可選）。
- 速率限制與防刷：關鍵端點（訂位 hold、登入、券驗證、支付）啟用較嚴的速率限制與 Captcha（若為匿名）。
- 日誌與可觀測：為每個請求產生 `request_id` 並於回應/錯誤中帶回；事件化關鍵動作。

1. 非功能性需求（NFR）
- 效能：
  - 列表查詢 P95 < 200ms；定價計算 P95 < 120ms；
  - 預約可用容量查詢 P95 < 150ms（快取/預聚合）。
- 可用性：
  - 行動優先；錯誤訊息可本地化；返回欄位穩定，版本變更採非破壞性新增欄位。
- 穩定性：
  - 以 Snapshot 為報表唯一來源，避免重算差異；支付與建立訂單端點支援冪等。

1. 測試與驗收（Testing & QA）
- 測試：
  - Pest v4 Feature 測試覆蓋：授權、驗證、錯誤碼、分頁/排序/篩選、定價順序（與 discounts 規格一致）。
  - 瀏覽器測試（選用）：關鍵 API 流程端到端（Sign-in → Cart → Checkout → Pay）。
- 驗收：
  - 端點對照各功能規格之「API 與事件」章節；
  - 金額欄位與順序符合折扣活動規格：單品/等級價 → 套餐 → 活動（滿件/滿額）→ 優惠券 → 服務費 → 稅。

1. 交叉連結（Cross References）
- 商城總體：[mall-spec.md](../../guides/mall-spec.md)
- 套餐：[combo-spec.md](../../guides/combos/combo-spec.md)
- 折扣活動：[discount-campaign-spec.md](../../guides/discounts/discount-campaign-spec.md)
- 優惠券：[coupon-spec.md](../../guides/coupon/coupon-spec.md)
- 生日折扣：[birthday-discount-spec.md](../../guides/discounts/birthday-discount-spec.md)
- 內用：[dine-in-spec.md](../../guides/dine-in/dine-in-spec.md)
- 預約：[reservation-spec.md](../../guides/reservations/reservation-spec.md)
- 後台財報：[financial-reporting-spec.md](../../guides/backstage/financial-reporting-spec.md)
- 客服後台：[customer-service-backstage-spec.md](../../guides/backstage/customer-service-backstage-spec.md)
- 資料庫模型總覽：[models-spec.md](../database/models-spec.md)
- 前端技術規格：[frontend-ui-tech-spec.md](../frontend/frontend-ui-tech-spec.md)
