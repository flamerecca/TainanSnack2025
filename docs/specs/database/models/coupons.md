# coupons 表／Coupon 模型

版本：v1.0  
最後更新：2025-10-03

用途
- 定義可由顧客主動兌換/輸入的優惠券。

欄位
- id BIGINT PK
- code VARCHAR(64) UNIQUE NOT NULL
- type ENUM('amount','percent','free_shipping','gift','birthday') NOT NULL
- amount_cents INT NULL（type=amount 時）
- percent INT NULL（0..100，type=percent 時）
- percent_cap_cents INT NULL（百分比折抵上限）
- channels JSON NOT NULL（例：["web","dine-in"]）
- scope JSON NOT NULL（包含/排除 SKU/分類）
- audience JSON NULL（tiers、tags、新戶等）
- schedule JSON NULL（start_at, end_at,...）
- usage_limit_per_user INT NULL
- usage_limit_total INT NULL
- status ENUM('draft','active','paused','archived') DEFAULT 'draft'
- metadata JSON NULL
- created_at, updated_at

索引
- code UNIQUE

關聯
- 1:N coupon_redemptions

注意事項
- 疊加與順序需依折扣活動規格；避免與活動重複讓利。

參考
- guides/coupon/coupon-spec.md
- guides/discounts/birthday-discount-spec.md
