# orders 表／Order 模型

版本：v1.0  
最後更新：2025-10-03

用途
- 商城訂單主檔，保存計價快照、金流/配送資訊。

欄位
- id BIGINT PK
- user_id BIGINT NULL FK -> users.id INDEX
- order_no VARCHAR(32) UNIQUE NOT NULL
- channel ENUM('web','dine-in') DEFAULT 'web' INDEX
- status ENUM('pending','paid','fulfilled','shipped','delivered','completed','cancelled') NOT NULL INDEX
- subtotal_cents INT NOT NULL
- discount_total_cents INT NOT NULL DEFAULT 0
- shipping_cents INT NULL
- tax_total_cents INT NOT NULL DEFAULT 0
- total_cents INT NOT NULL
- currency CHAR(3) DEFAULT 'TWD'
- snapshot JSON NULL（pricing breakdown、ingredients/allergens、稅率、活動/券來源）
- shipping_address JSON NULL
- billing_address JSON NULL
- notes TEXT NULL
- created_at, updated_at

索引
- (user_id), (channel), (status), (created_at)

關聯
- 1:N order_items, payments, refunds, shipments

注意事項
- snapshot.pricing 應完整記錄每層折扣與稅；為報表唯一真實來源（SSOT）。
