# discount_campaigns 表／DiscountCampaign 模型

版本：v1.0  
最後更新：2025-10-03

用途
- 定義自動生效的折扣活動（滿額/滿件/組合/加價購/單品特價/時段價/等級價）。

欄位
- id BIGINT PK
- name VARCHAR(160) NOT NULL
- type ENUM('order_threshold','item_quantity','bundle','addon','item_price','happy_hour','tier_price') NOT NULL
- channels JSON NOT NULL（['web','dine-in']）
- scope JSON NOT NULL（all/categories/products/skus + excludes）
- audience JSON NULL（tiers, tags, is_new_customer, last_purchase_days_gt 等）
- schedule JSON NULL（start_at, end_at, days_of_week[], time_ranges[]）
- rule JSON NOT NULL（依 type：threshold/amount/percent/steps、bundle、addon、tier）
- stacking JSON NULL（allow_with_coupons, same_level_strategy, max_discount_per_order）
- priority INT DEFAULT 100
- status ENUM('draft','active','paused','archived') DEFAULT 'draft'
- metadata JSON NULL
- created_at, updated_at

索引
- (status), (priority), (created_at)

關聯
- 1:N discount_campaign_logs

注意事項
- 計價順序需與 Mall/Dine-in 一致；不得導致負價。

參考
- [discount-campaign-spec.md](../../../guides/discounts/discount-campaign-spec.md)
- [mall-spec.md](../../../guides/mall-spec.md)
- [dine-in-spec.md](../../../guides/dine-in/dine-in-spec.md)
