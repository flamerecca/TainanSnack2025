# carts 表／Cart 模型

版本：v1.0  
最後更新：2025-10-03

用途
- 暫存購物車（可匿名或登入使用者）。

欄位
- id BIGINT PK
- user_id BIGINT NULL FK -> users.id INDEX
- channel ENUM('web','dine-in') DEFAULT 'web' INDEX
- metadata JSON NULL
- created_at, updated_at

關聯
- 1:N cart_items

注意事項
- 匿名購物車可用 cookie/session 關聯；登入後合併策略需定義。
