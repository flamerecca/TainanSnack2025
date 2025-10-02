# product_ingredients 表（Pivot）

版本：v1.0  
最後更新：2025-10-03

用途
- 維護產品/食材關聯，並標示關係型態（含有/可能含有）。

欄位
- product_id BIGINT FK -> products.id
- ingredient_id BIGINT FK -> ingredients.id
- relation ENUM('contains','may_contain') DEFAULT 'contains'
- created_at DATETIME

約束/索引
- UNIQUE(product_id, ingredient_id, relation)
- product_id INDEX, ingredient_id INDEX

注意事項
- may_contain 用於過敏避險提醒顯示次強度。

參考
- [ingredients-usage-spec.md](../../../guides/ingredients-usage-spec.md)
