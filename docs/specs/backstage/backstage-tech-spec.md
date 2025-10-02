# 後台系統技術規格（Backstage Technical Specification）

版本：v1.0
狀態：初版（MVP）
最後更新：2025-10-03

目的（Purpose）
- 根據各功能規格書，定義後台系統（Backstage，採用 Filament）的技術落地方案：技術棧、模組邊界、授權與導覽、資料存取、事件/佇列、匯入匯出、審計觀測與非功能性需求。
- 作為工程實作的藍圖與一致性依據，確保與 Mall、Dine-in、Reservations、Finance、Customer Service 等模組資料與流程一致。

範圍（Scope）
- 涵蓋：架構設計、目錄與檔案慣例、Filament Resource/Page/Widget 規劃、授權（Policies/Gates/Roles）、Eloquent 與快照策略、背景工作與匯出、檔案儲存、設定管理、觀測與審計、安全性、部署與測試策略。
- 不含：前台（Mall/PWA）與具體視覺稿；不含第三方 ERP/會計整合實作細節（另立文件）。

技術棧與相依（Stack）
- Laravel 12（精簡結構，無 app/Http/Middleware，設定於 bootstrap/app.php）
- PHP 8.4
- Livewire 3、Volt（視專案使用情境）
- Filament Admin（Backstage UI 框架）
- Tailwind CSS v4（管理後台樣式，隨 Filament 預設）
- 資料庫：MySQL 8+/MariaDB 相容；金額欄位以整數分（cents）
- 佇列：Redis（建議）
- 儲存：S3 兼容或本地 storage/app（匯出/匯入）

導覽與 IA（Information Architecture）
- Menu 群組（與 guides/backstage/backstage-spec.md 一致）：
  - Catalog（Ingredients、Products、SKUs、Combos）
  - Orders（Orders、Shipments）
  - Promotions（Coupons、Discount Campaigns）
  - Customers（Users、Addresses、Segments）
  - Dine-in（Areas、Tables、Sessions/Orders/Payments、KDS 看板）
  - Reservations（日曆/時段、訂位、押金、候補）
  - Customer Service（Tickets、SLA、Macros、Templates、Reports）
  - Reports（Dashboards、Sales、Products、Promotions、Taxes、Reconciliation）
  - Finance（Payouts、Fees/Tax Settings、Exports）
  - Settings（General、Roles & Permissions、Audit）

角色與權限（Authorization）
- 角色（參考各規格）：Admin、Finance、Ops、Agent、Lead、Kitchen、Cashier、Host、Waiter。
- 原則：
  - 使用 Laravel Policies + Gates 實作資源級與動作級別授權。
  - Filament Navigation 依角色動態顯示；欄位遮罩（PII）由 Policy 控制（可透過自訂 Presenter 或 Form field ->hidden/->disabled）。
- 敏感資料遮罩：
  - phone、email、address 顯示時預設遮罩；具備「view_pii」權限者可點擊揭露（事件記錄於 audits）。

資料存取與模型（Data Access）
- ORM：優先使用 Eloquent，避免 DB::；查詢大量報表時使用 read-only 連線或預聚合。
- 金額欄位：使用整數分；呈現時以 Money Value Object 或 helper 轉換。
- 快照：
  - orders.snapshot、dine_orders.snapshot 與 order_items.snapshot 為計價與食材/過敏的唯一真實來源（SSOT）。
  - reports 以 snapshot.pricing 為基礎計算，避免重算漂移。
- 避免 N+1：後台列表預設 with() 所需關聯；大表使用 cursor 或 chunk 處理匯出。

Filament 資源與頁面規劃（Resources/Pages/Widgets）
- Resources（舉例）：
  - IngredientResource、ProductResource、ProductSkuResource、ComboResource
  - OrderResource、ShipmentResource
  - CouponResource、DiscountCampaignResource
  - UserResource、AddressResource
  - AreaResource、TableResource、DineSessionResource、DineOrderResource、DinePaymentResource
  - ReservationCalendarResource、ReservationTimeslotResource、ReservationResource、ReservationDepositResource
  - TicketResource、CategoryResource（CS）、SlaPolicyResource、MacroResource、ReplyTemplateResource
  - PayoutResource、PayoutItemResource、TaxSettingPage（Page）、FeeSettingPage（Page）
- Pages/Widgets：
  - ReportsDashboard（Widget cards：Revenue、AOV、Refund Rate、Discount Loss、Tax、Net）
  - ReconciliationPage（上傳對帳單、比對結果）
  - KDSBoard、DineFloorBoard（桌台狀態）
  - ReservationsCalendar（FullCalendar 或自製）

匯入/匯出與背景工作（Jobs & Exports/Imports）
- 匯出：
  - 使用 Queue 產生大型 CSV/Excel；產物存 storage 或 S3，回傳簽名 URL（有效期可設定）。
  - 命名規則：{report}_{from}_{to}_{filters}_{timestamp}.csv
- 匯入：
  - Reconciliation CSV（payout 對帳）：上傳 → 解析 → 新增/更新 payouts 與 payout_items。
  - 驗證重複 reference 與欄位格式，提供預覽與錯誤匯出。
- 失敗重試：
  - Queue job 設定 tries/backoff；使用 failure queue 記錄與告警。

事件與整合（Events & Integration）
- 關鍵事件（參與可觀測與對外 webhook）：
  - Finance：PayoutImported, PayoutReconciled, ReportExportRequested, ReportExportGenerated
  - CS：TicketCreated, TicketAssigned, TicketSlaWarning, TicketSlaBreached, TicketResolved, TicketClosed, RefundRequested
  - Dine-in：TableSeated, OrderPlaced, ItemReady, BillSettled, TableCleaned
  - Reservations：ReservationHeld, ReservationConfirmed, ReservationCheckedIn, ReservationNoShow
  - Promotions：CampaignMatched, CampaignApplied
- 事件儲存：
  - Laravel events + listeners；重要事件另寫入 audits 或 domain-specific logs（JSON）。

審計與可觀測性（Audit & Observability）
- 審計（audits）：
  - 變更設定（稅率/費率/權限/模板/巨集）、敏感資料揭露、對帳匯入/匯出產生、手動調整（finance_adjustments）。
  - 建議表：audits(id, actor_id, action, entity_type, entity_id, payload, created_at)。
- 監控：
  - 應用層：請求/SQL/Queue 指標；報表查詢 P95；匯出耗時；對帳成功率。
  - 記錄到 logs 與集中式 APM（若有）。

安全性（Security）
- 認證：Fortify（或既有 Auth）搭配角色權限。
- 授權：Policies + Gates，最小許可原則；匯出檔案以簽名 URL 且限時效。
- 輸入驗證：FormRequest 或 Filament 表單規則（與 guides 規格相符）。
- 檔案安全：附件與匯入進行 MIME/大小白名單；病毒掃描（若有整合）。
- 資料隱私：PII 遮罩與審計；匯出移除敏感欄位或部分遮罩。

效能與 NFR（Performance & NFR）
- 報表查詢 P95 < 200ms（快取 + 預聚合）；大型匯出 10 萬列 < 10 分鐘。
- KDS 與桌台看板更新延遲 < 1s（Broadcast/輪詢）。
- 高併發保護：對 timeslots hold/confirm 使用鎖（Reservations）；對對帳匯入使用去重策略。

部署與設定（Deployment & Config）
- Config：所有環境差異放於 config/* 與 .env（不得於程式中直接使用 env()）。
- Queue/Cache/Session 採 Redis； Horizon（可選）監控工作佇列。
- 任務排程：
  - 每日 00:05 生日優惠批次（若採用）；
  - 報表預聚合（可選）；
  - 過期 hold 清理（Reservations）。
- 資料遷移：
  - 依 docs/specs/database/models*.md 欄位設計進行 migration；修改欄位需完整列舉原屬性避免屬性流失。

測試策略（Testing）
- 使用 Pest v4：
  - Feature：每個 Resource/Page 的權限與表單驗證測試；事件發射與審計記錄。
  - Browser（如採用）：關鍵流程（對帳匯入、儀表板篩選、工單回覆）。
  - Dataset：表單規則（數值範圍、列舉值）。
- 工廠：為核心模型建立 factories 與狀態（如 orders 有 paid/fulfilled 等）。

模組落地對照（Mapping Summary）
- Finance/Reporting：對應 payments/refunds/taxes/payouts/payout_items；以 snapshot.pricing 產生度量。
- Customer Service：tickets/* 與 audits；檔案上傳與 PII 遮罩。
- Dine-in：areas/tables/dine_sessions/dine_orders/items/payments；KDS 與桌台看板。
- Reservations：calendars/timeslots/reservations/deposits/waitlists/blackouts；交接 dine_sessions。
- Promotions：coupons/discount_campaigns 與 logs；模擬器（非必須）；優先序與疊加一致。

風險與緩解（Risks & Mitigations）
- 定價/稅務順序不一致 → 以折扣活動規格之順序與 snapshot 為準；建立自動化驗證（單元測試）。
- 對帳對應失敗 → 引入公差/小數舍入策略；手動調整流程與審計。
- 大量匯出效能 → 隊列化與分批串流輸出；索引優化與唯讀連線。

交叉連結（Cross References）
- Backstage 功能規格：[backstage-spec.md](../../guides/backstage/backstage-spec.md)
- 財報管理：[financial-reporting-spec.md](../../guides/backstage/financial-reporting-spec.md)
- 客服後台：[customer-service-backoffice-spec.md](../../guides/backstage/customer-service-backstage-spec.md)
- 模型總覽：[models-spec.md](../database/models-spec.md)
- 個別模型：[README.md](../database/models/README.md)
- 折扣活動：[discount-campaign-spec.md](../../guides/discounts/discount-campaign-spec.md)
- 套餐：[combo-spec.md](../../guides/combos/combo-spec.md)
- 內用：[dine-in-spec.md](../../guides/dine-in/dine-in-spec.md)
- 訂位：[reservation-spec.md](../../guides/reservations/reservation-spec.md)
- 商城總體：[mall-spec.md](../../guides/mall-spec.md)
