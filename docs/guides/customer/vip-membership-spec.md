# VIP 會員規格書（VIP Membership Spec)

版本：v1.0
狀態：初版（MVP）
最後更新：2025-10-03

1. 目的（Purpose）
- 建立「會員等級（含 VIP）」制度的標準定義、升降級規則與系統整合，提升留存、提高客單與回購。
- 與商城（Mall）、折扣活動（Discount Campaigns）、優惠券（Coupons）、生日活動（Birthday）與後台（Filament）一致整合。

1. 範圍（Scope）
- 涵蓋：等級層級設計、資格與週期、升降級與保級、權益（等級價、免運、專屬券、優先客服）、資料模型與事件、後台管理、API 與驗收。
- 不含：點數/里程系統（另立文件）。

1. 名詞定義（Terms）
- 等級（Tier）：會員分級，如 basic / silver / gold / vip。資料模型見 models-spec：users.tier。
- 週期（Cycle/Qualification Period）：計算升降級資格的時間窗（例如滾動 12 個月或曆年）。
- 門檻（Threshold）：等級判定的條件，如「近 12 個月累積消費金額/次數」。
- 保級（Retention）：達成最低標準即保留等級；未達則降級或緩衝期。
- 等級價（Tier Pricing）：依等級提供的自動價格優惠（參考 discounts/discount-campaign-spec 的 tier_price）。

1. 等級設計（建議）
- 基本層級：basic → silver → gold → vip。
- 建議門檻（可於後台設定）：
  - silver：近 12 個月累積消費 ≥ NT$3,000 或 ≥ 3 筆訂單。
  - gold：近 12 個月累積消費 ≥ NT$8,000 或 ≥ 8 筆訂單。
  - vip：近 12 個月累積消費 ≥ NT$15,000 或 ≥ 12 筆訂單。
- 緩衝與降級：
  - 週期結束時若未達當前等級標準，降一級；提供 30 天緩衝觀察期（可選）。
  - 新升等後至少保級 90 天（最低保級期）。

1. 權益（Benefits，MVP）
- 等級價（自動）：
  - silver：95 折；gold：92 折；vip：9 折（對應 discount-campaign-spec 的 tier_price 規則）。
  - 覆蓋範圍與排除清單可設定（如特價品排除）。
- 運費：
  - gold 以上滿 NT$399 免運；VIP 全站免運或更低門檻（可設定）。
- 專屬券：
  - 每等級升等時自動簽發一次性折價券（amount/percent/免運擇一，依 coupon-spec）。
- 生日加碼：
  - VIP 生日可得更高面額或更長視窗（參考 discounts/birthday-discount-spec）。
- 客服：
  - VIP 工單優先級自動+1（參照 backstage/customer-service-backoffice-spec）。

1. 疊加與計價順序（與現有規格對齊）
- 計價順序遵循 discounts/discount-campaign-spec：
  1) 單品特價/等級價（tier_price）→
  2) 套餐（combo）→
  3) 活動（滿件/滿額等）→
  4) 優惠券（coupon）→
  5) 服務費（內用）→
  6) 稅金。
- 疊加原則：
  - 等級價屬於第一層，與同層其他單品特價取其一（最佳利益或優先序）。
  - 與優惠券可疊但遵守上限與不為負；若活動明示不允許疊加則遵循活動設定。

1. 資料模型（延伸與對齊 models-spec）
- users（已存在；見 docs/specs/database/models-spec.md）：
  - tier enum{'basic','silver','gold','vip'} default 'basic'
  - tags json（可用於分眾）
- user_tier_histories（建議）：
  - id, user_id, from_tier, to_tier, reason{'upgrade','downgrade','retention'}, qualified_amount_cents, qualified_orders, evaluated_at, metadata json
  - 用途：審計升降級決策與報表。
- user_tier_metrics（可選，預聚合）：
  - id, user_id, window_start, window_end, amount_cents, orders_count, updated_at
- discount_campaigns（參考）：
  - audience.tiers[] 以及 type='tier_price' 的 rule（如 vip 9 折）。
- coupons（參考）：
  - tags:['tier-upgrade'] 或 type 對應升等券。

1. 升降級邏輯（MVP）
- 計算窗口：滾動 365 天（含今日）。
- 升級：
  - 若符合更高等級門檻，立即升級至最高符合等級（跳級允許）。
  - 升級後觸發事件與通知，簽發升等券（若有設定）。
- 降級：
  - 每月 1 日批次評估：若在滾動窗內未達當前等級標準，降一級；若設定緩衝期則延至緩衝期滿再評估。
- 保級：
  - 若達最低保級標準或處於最低保級期內，維持等級。

1. 後台（Filament）
- 設定：
  - 等級列表與順序、每級門檻（金額/筆數 二擇一或同時達成之一）、緩衝期/最低保級期、免運門檻、等級價與排除清單、升等券模板、生日視窗加碼。
- 作業：
  - 會員檔案檢視等級、當期累積與預估下一次評估結果；手動調整（需原因與審計）。
  - 批次任務：升降級試算、實際執行、回滾策略。
- 報表：
  - 各等級會員數、升降級量、留存率、等級 GMV 與毛利、等級價折損概況。

1. API 與事件（參考）
- API：
  - GET  /api/me/tier → {tier, progress:{amount_cents, orders_count, next_tier, thresholds}}
  - POST /api/admin/tiers/recalculate → 觸發批次（需權限）
- 事件：
  - TierUpgraded, TierDowngraded, TierRetained, TierVoucherIssued

1. 表單與驗證
- 後台：
  - 門檻需為非負數；金額以整數分；等級順序不可造成循環；排除清單與範圍不可衝突。
- 前台：
  - 讀取僅顯示；若提供申訴/人工校正請求，需驗證附件與原因。

1. QA 驗收標準
- 給定測試用會員與訂單資料，升級/降級/保級決策與預期相符；跳級邏輯正確。
- 計價：等級價在購物車與內用結帳中正確生效，與優惠券/活動疊加符合順序與上限規則。
- 後台：可正確設定門檻與權益；批次執行與報表可運作。

1. 非功能性需求（NFR）
- 效能：
  - 單次會員等級查詢 P95 < 80ms；日批次 10 萬會員在 15 分鐘內完成（預聚合/索引）。
- 可用性：
  - 會員中心清楚顯示進度與下一級門檻；多語系。
- 可觀測性：
  - 升降級事件化並可追蹤；後台有試算與審計紀錄。
- 安全：
  - 僅授權人員可手動調整；所有改動皆留痕。

1. 風險與緩解
- 門檻過高/過低導致體驗落差 → 先以 MVP 試行，觀測 GMV/毛利與留存，再調整。
- 等級價疊加造成過度讓利 → 設定單筆/單日折扣上限，並於報表監控折損率。
- 批次計算成本高 → 使用滾動視窗預聚合（user_tier_metrics）與異動事件驅動（新訂單入帳觸發增量更新）。

1. 與其他規格整合
- 商城：docs/guides/mall-spec.md
- 折扣活動：docs/guides/discounts/discount-campaign-spec.md（tier_price 與 audience.tiers）
- 優惠券：docs/guides/coupon/coupon-spec.md（升等券/專屬券）
- 生日優惠：docs/guides/discounts/birthday-discount-spec.md（VIP 加碼）
- 客服：docs/guides/backstage/customer-service-backoffice-spec.md（VIP 工單優先）
- 財報：docs/guides/backstage/financial-reporting-spec.md（等級價折損於報表彙總）
