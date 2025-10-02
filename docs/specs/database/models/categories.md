# categories 表／Category 模型

版本：v1.0  
最後更新：2025-10-03

用途
- 產品分類（層級分類）。

欄位
- id BIGINT PK
- name VARCHAR(120) NOT NULL
- slug VARCHAR(191) UNIQUE NOT NULL
- parent_id BIGINT NULL（自關聯）
- created_at DATETIME

索引
- slug UNIQUE
- parent_id INDEX

關聯
- 1:N 子分類（self-relation）
- 1:N products
