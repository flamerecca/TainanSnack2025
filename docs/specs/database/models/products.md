# products 表／Product 模型

版本：v1.0  
最後更新：2025-10-03

用途
- 代表可售賣商品（非具體規格），與分類、食材關聯，承載媒體與描述。

欄位
- id BIGINT PK
- name VARCHAR(160) NOT NULL
- slug VARCHAR(191) UNIQUE NOT NULL
- description TEXT NULL
- status ENUM('draft','active','archived') DEFAULT 'draft'
- category_id BIGINT NULL FK -> categories.id INDEX
- media JSON NULL（圖/影片列表）
- metadata JSON NULL（自定屬性）
- created_at, updated_at

索引
- slug UNIQUE
- category_id INDEX

關聯
- 1:N product_skus
- N:M ingredients via product_ingredients
- N:1 categories

注意事項
- 下架（archived）不影響歷史訂單快照；前台需隱藏。

參考
- [mall-spec.md](../../../guides/mall-spec.md)
- [models-spec.md](../models-spec.md)
