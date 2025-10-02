# cart_items 表／CartItem 模型

版本：v1.0  
最後更新：2025-10-03

用途
- 購物車中的各項目，含 SKU/選項與過敏快照。

欄位
- id BIGINT PK
- cart_id BIGINT FK -> carts.id INDEX
- product_id BIGINT FK -> products.id
- sku_id BIGINT NULL FK -> product_skus.id
- qty INT NOT NULL CHECK(qty>0)
- price_cents INT NOT NULL（當下價格）
- name VARCHAR(200) NOT NULL（快照名稱）
- options JSON NULL（加料/辣度等）
- allergens JSON NULL（彙整結果）
- created_at, updated_at

關聯
- N:1 carts, products, product_skus

注意事項
- name/options/allergens 於入單時複製至 order_items.snapshot。
