# ingredient_categories 表

版本：v1.0  
最後更新：2025-10-03

用途
- 食材階層分類（如 海鮮/堅果/乳製品 等）。

欄位
- id BIGINT PK
- name VARCHAR(120) NOT NULL
- parent_id BIGINT NULL（自關聯）
- created_at DATETIME

索引
- parent_id INDEX
