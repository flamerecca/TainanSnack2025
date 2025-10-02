# product_skus 表／ProductSku 模型

版本：v1.0  
最後更新：2025-10-03

用途
- 具體可售賣規格（尺寸/口味/份量）。

欄位
- id BIGINT PK
- product_id BIGINT FK -> products.id INDEX
- sku VARCHAR(64) UNIQUE NOT NULL
- name VARCHAR(160) NOT NULL
- price_cents INT NOT NULL
- compare_at_price_cents INT NULL
- tax_class ENUM('standard','reduced','zero') DEFAULT 'standard'
- status ENUM('active','archived') DEFAULT 'active'
- attributes JSON NULL（份量/辣度等）
- created_at, updated_at

索引
- sku UNIQUE
- product_id INDEX

關聯
- N:1 products

注意事項
- 金額皆以整數分儲存；價格調整不影響既有訂單快照。
