# customers 表／Customer 模型

版本：v1.0  
最後更新：2025-10-03

用途
- 保存顧客帳號與屬性（生日、等級、行銷同意與標籤），作為 Mall / Dine-in / Reservations / CS 的關聯主體。

欄位
- id BIGINT PK
- name VARCHAR(120) NOT NULL
- email VARCHAR(191) UNIQUE NULL
- phone VARCHAR(32) NULL INDEX
- password VARCHAR(255) NULL（支援訪客或第三方登入）
- birthday DATE NULL
- timezone VARCHAR(64) NULL
- birthday_marketing_opt_in BOOLEAN DEFAULT FALSE
- birthday_verified_at DATETIME NULL
- last_birthday_reward_at DATETIME NULL
- tier ENUM('basic','silver','gold','vip') DEFAULT 'basic' INDEX
- tags JSON NULL（字串陣列）
- metadata JSON NULL
- created_at DATETIME, updated_at DATETIME

索引
- email UNIQUE
- phone INDEX
- tier INDEX
- birthday INDEX（生日行銷批次）

關聯
- 1:N addresses, orders, reservations, tickets
- N:M ingredients via user_allergen_ingredients / user_disliked_ingredients

注意事項
- Email/Phone 擇一可用；需支援匿名/訪客訂單對應（事後合併帳號）。
- tags 用於分眾與活動；避免存放敏感資訊。

參考
- [customer-spec.md](../../../guides/customer/customer-spec.md)
- [birthday-discount-spec.md](../../../guides/discounts/birthday-discount-spec.md)
- [models-spec.md](../models-spec.md)
