# user_disliked_ingredients 表（Pivot）

版本：v1.0  
最後更新：2025-10-03

用途
- 紀錄使用者「不喜歡/不吃」的食材，用於結帳次要提醒與推薦排除。

欄位
- user_id BIGINT FK -> users.id
- ingredient_id BIGINT FK -> ingredients.id
- created_at DATETIME

約束/索引
- UNIQUE(user_id, ingredient_id)
- user_id INDEX, ingredient_id INDEX

注意事項
- 與過敏分離管理；提醒強度不同。

參考
- [customer-dislikes-spec.md](../../../guides/customer/customer-dislikes-spec.md)
- [ingredients-usage-spec.md](../../../guides/ingredients-usage-spec.md)
