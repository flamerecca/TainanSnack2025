# 管理後台規格書（Backstage Admin Spec — Filament）

版本：v1.0  
狀態：初版  
最後更新：2025-10-03

1. 目的與願景
- 建立「台南小吃商城」管理後台（Backstage）的統一規格，支援商務、營運、客服、倉儲託管日常作業。
- 採用 Filament Admin 作為後台框架，利用其資源（Resources）、頁面（Pages）、小工具（Widgets）與權限整合，快速構建一致的後台體驗。

1. 技術選型與架構
- 後台框架：Filament Admin（標記為使用 Filament；實作細節與版本另案，與現有 Livewire v3、Laravel 12 相容）。
- 基礎：Laravel 12、Livewire v3、Tailwind CSS v4。
- UI：以 Filament 元件優先；若有自訂頁面，沿用 Tailwind v4 與現有設計語彙。
- 認證/授權：沿用應用 Auth（Fortify）與 Gate/Policies；角色/權限可用 Spatie Permissions（若採用，另案），或使用 Filament 的原生守衛整合。

1. 範圍（MVP）
- 涵蓋：用戶與角色、食材字典（ingredients）、商品與規格（Products/SKUs，可先以簡版）、訂單與出貨、客服工單、報表與儀表板、系統設定、審計與記錄。
- 不含：供應商與批次/COA、複雜 WMS/OMS，自動排程最佳化（另案）。

1. 導航與資訊架構（IA）
- 儀表板（Dashboard）：
  - 今日訂單/營收、熱門商品、過敏強提醒觸發數、客服 SLA 指標（P95 首響）。
  - 最近待出貨清單、異常（溫層、延誤）提醒卡片。
- 商品與字典：Products、Ingredients（含別名/群組）、Categories。
- 訂單與物流：Orders、Shipments（出貨單/物流單號）、Pick/Pack 視圖（列印）。
- 顧客：Customers（含偏好/不喜歡/過敏摘要只讀）、匯入/匯出。
- 客服：Tickets（分類/優先級/狀態流、宏），Reports。
- 行銷（可選）：Coupons/Promotions（簡版）。
- 系統：Settings、Users & Roles、Audit Logs。

1. 角色與權限（建議）
- Admin：全域讀寫；可調整設定/權限/報表匯出。
- Ops（營運/倉儲）：商品、訂單、出貨、印單；不可變更系統設定與權限。
- CS（客服）：讀訂單與顧客資料、編輯 Tickets、使用宏、申請退款/補寄（受限額度）。
- Analyst（分析）：唯讀數據與匯出；不可見個資完整值（遮罩）。
- 權限粒度：依資源（Resource）與動作（view/list/create/update/delete/export）配置；敏感欄位（電話/地址）支援遮罩與提升權限才可顯示完整。

1. 功能模組與規格
6.1 Ingredients（字典，參見 docs/specs/database/ingredients-database.md）
- 欄位：name 唯一、aliases JSON、allergen_group、is_active、metadata。
- 作業：新增/編輯/下架；aliases 搜尋；群組維護；合併重複（Merge）與審核候選詞。
- 外掛動作：批次匯入/匯出 CSV；審計寫入 Audit Logs。

6.2 Products / SKUs（簡版）
- 主要欄位：名稱、分類、規格/份量、價格、保存/加熱說明、ingredients 多對多（含 may_contain）。
- 作業：新增/編輯/上下架、關聯 ingredients；版本化（可選，另案）。
- 顯示：關聯過敏群組摘要；供客服/出貨參考。

6.3 Orders 與 Shipments（參見 docs/guides/mall-spec.md）
- Orders：狀態流（待付款→已付款→待出貨→已出貨→已送達→完成），metadata 保存過敏/不喜歡快照與提醒勾選。
- Shipments：物流商、單號、出貨單列印（含過敏摘要）、包裹內容。
- 作業：搜尋、篩選、更新出貨資訊、列印撿貨/廚房單、異常標記（溫層/缺漏/破損）。

6.4 Customers（參見 docs/guides/customer-spec.md）
- 基礎資料、等級/標籤、最近訂單；偏好（不喜歡/過敏）只讀摘要與跳轉前台/專頁處理。
- 作業：更新標籤與等級；匯入/匯出（遮罩個資）。

6.5 Customer Service / Tickets（參見 docs/guides/customer-service-spec.md）
- 欄位與狀態機依規格；支援分類、優先級、SLA、宏（Macros），審計 ticket_actions。
- 作業：建立/分配/回覆/狀態流轉；退款/補寄動作（需權限與審計）。

6.6 Reports / Dashboard
- 指標：訂單量與營收、熱門商品/食材、過敏強提醒觸發率、SLA 指標、溫層/延誤/缺漏事件數。
- 匯出：CSV；大型匯出採隊列（Queue）並提供完成通知。

6.7 Settings
- 一般：店家資訊、聯絡方式、客服營業時間、SLA 參數。
- 物流：配送方式（冷藏/常溫）、門檻、黑名單區域。
- 風險與提示：過敏強提醒策略、may_contain 提示級別、文案設定。

1. 表單與驗證（Filament 建議實作）
- 使用 Filament Forms 元件；欄位驗證沿用 Laravel FormRequest 規則。
- 友善提示：異常欄位即時標示、必填星號、說明文字與外部參考（如「加熱說明」模板）。
- 大欄位：說明/內容採 Markdown 編輯器（若有）。

1. 工作流與自動化
- 訂單出貨：付款→配單→列印→出貨→更新單號→通知顧客。
- 過敏避險：顯示顧客過敏快照於訂單與出貨單，提醒倉儲核對。
- 客服 SLA：距逾時 T-5 分提醒；逾期自動升級；加入注意標籤。
- 字典審核：自由輸入候選詞審核通過即合併至 ingredients 並觸發重新索引。

1. 欄位遮罩與安全
- 電話/地址/Email 以遮罩顯示；需更高權限才可解除遮罩查看完整值（操作記錄入審計）。
- 匯出僅限具備權限的角色；檔案有效期與簽名 URL；匯出操作寫入 Audit Logs。

1. 審計與可觀測性
- 全域審計：重要動作（狀態更動、退款、補寄、字典合併）寫入 audit_logs，包含 who/when/what/from/to。
- 事件化：CheckoutAllergenWarningTriggered、UserUpdatedPreferences、TicketEscalated 等以事件/日誌記錄，供報表與監控使用。

1. 非功能性需求（NFR）
- 效能：
  - 列表 P95 < 200ms、搜尋/篩選 P95 < 250ms；大型查詢使用索引與必要的 eager loading。
- 可用性：
  - 鍵盤快捷、批次操作、支援暗色模式（若 Filament 主題支援）。
- 可觀測性：
  - 寫入結構化日誌；關鍵儀表卡片可自訂期間與維度。
- 安全：
  - CSRF、XSS 防護；權限最小化；檔案掃毒（附件）。

1. 驗收標準（QA）
- 儀表板：能顯示今日關鍵指標與待辦清單，數值與資料庫一致。
- 字典：ingredients 可新增/編輯/下架與合併；aliases 搜尋命中；審計留存。
- 商品：可關聯 ingredients 與 may_contain；過敏群組摘要正確。
- 訂單/出貨：可搜尋/篩選、列印出貨單；物流單號更新並通知。
- 顧客：可依名稱/Email/電話/標籤/等級搜尋；標籤與等級可編輯；個資遮罩正確。
- 客服：工單狀態流與宏可用；退款/補寄動作受權限限制並記錄。
- 報表：可匯出 CSV；大型匯出走隊列並在完成後提示。

1. 風險與緩解
- Filament 與現有設計系統不一致 → 以後台自成體系，前台沿用既有；必要時客製主題。
- 欄位/功能過多造成複雜度上升 → 模組化導覽與搜尋優先，逐步啟用功能旗標。
- 過敏資料顯示錯位風險 → 以訂單快照為準；重要頁面醒目標示「以快照為準」。

1. 未來擴充
- 供應商/批次/COA 與追溯；推播/行銷自動化；配方版本管理與差異比對。
- 權限審批流程（工作流引擎）；多據點門市/倉儲分權；操作錄影與回放。

參考文件：
- [mall-spec.md](../mall-spec.md)
- [ingredients-usage-spec.md](../ingredients-usage-spec.md)
- [customer-spec.md](../customer/customer-spec.md)
- [customer-allergens-spec.md](../customer/customer-allergens-spec.md)
- [customer-dislikes-spec.md](../customer/customer-dislikes-spec.md)
- [customer-service-spec.md](../customer/customer-service-spec.md)
