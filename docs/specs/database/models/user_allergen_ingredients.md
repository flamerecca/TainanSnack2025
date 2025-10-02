# user_allergen_ingredients 表（Pivot）

版本：v1.0  
最後更新：2025-10-03

用途
- 紀錄使用者標記的過敏食材，用於結帳強提醒與推薦排除。

欄位
- user_id BIGINT FK -> users.id
- ingredient_id BIGINT FK -> ingredients.id
- created_at DATETIME

約束/索引
- UNIQUE(user_id, ingredient_id)
- user_id INDEX, ingredient_id INDEX

注意事項
- 僅代表「過敏」，不代表「不吃」；兩者分開維護。

參考
- [customer-allergens-spec.md](../../../guides/customer/customer-allergens-spec.md)
- [ingredients-usage-spec.md](../../../guides/ingredients-usage-spec.md)
