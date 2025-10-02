# ingredients 表／Ingredient 模型

版本：v1.0  
最後更新：2025-10-03

用途
- 食材標準字典，提供商品配方、過敏與不吃偏好的對照依據。

欄位
- id BIGINT PK
- code VARCHAR(64) UNIQUE NOT NULL（內部代碼）
- name VARCHAR(120) NOT NULL
- aliases JSON NULL（同義詞 / 別名）
- allergen_groups JSON NULL（如 ["peanut","milk"]）
- may_contain JSON NULL（可能含有）
- status ENUM('active','archived') DEFAULT 'active'
- created_at, updated_at

索引
- code UNIQUE

關聯
- N:M products via product_ingredients
- N:M users via user_allergen_ingredients / user_disliked_ingredients（從使用面）

注意事項
- 名稱與別名需審核；archived 僅代表停止新用，歷史快照仍保留。

參考
- specs/database/ingredients-database.md
- [ingredients-usage-spec.md](../../../guides/ingredients-usage-spec.md)
