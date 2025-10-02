# addresses 表／Address 模型

版本：v1.0  
最後更新：2025-10-03

用途
- 保存使用者的配送/帳單地址；支持預設地址。

欄位
- id BIGINT PK
- user_id BIGINT FK -> users.id INDEX
- name VARCHAR(120) NOT NULL
- phone VARCHAR(32) NOT NULL
- line1 VARCHAR(200) NOT NULL
- line2 VARCHAR(200) NULL
- city VARCHAR(120) NOT NULL
- region VARCHAR(120) NOT NULL
- postal_code VARCHAR(20) NOT NULL
- country CHAR(2) NOT NULL DEFAULT 'TW'
- is_default BOOLEAN DEFAULT FALSE INDEX
- created_at, updated_at

關聯
- N:1 users

注意事項
- 一個使用者最多僅一筆 is_default=true（應由應用層保證）。
- 電話建議存 E.164。
