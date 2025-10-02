# 後台財報管理系統規格書（Financial Reporting Backoffice Spec）

版本：v1.0
狀態：初版（MVP）
最後更新：2025-10-03

1. 目的（Purpose）
- 建立可於後台（Filament）使用的「財務/報表管理」功能，支援對商城（Mall）與內用（Dine-in）之營收、退款、稅金、費用、與金流撥款等數據進行觀測、對帳與匯出。
- 以「可驗證、可追溯」為核心，提供分通路（web/內用）、分門市、分商品與分類的營運財務視角；支援優惠券與折扣活動的折損分析與稅務合規。

1. 範圍（Scope）
- 涵蓋：收入與銷售分析、平均客單、退款與取消、稅金彙整、運費與成本（若有）、支付費率與平台費、金流對帳與撥款、通路/門市/時段分析、產品與分類績效、優惠與折扣影響、匯出與 API。
- 不含：會計總帳/憑證入帳（另立 ERP/會計整合文件）。

1. 名詞定義（Terms）
- 營收（Revenue）：完成之訂單/結帳所產生之含稅或未稅銷售額（依設定）。
- 實收（Net Received）：扣除退款、折扣、平台/金流費後之實際入帳金額（依金流撥款計算）。
- 折扣損失（Discount Loss）：優惠券與折扣活動造成之價格讓利總額。
- 稅金（Tax）：依地區規則計算之銷售稅/營業稅，計價順序參考折扣活動規格。
- 撥款（Payout）：金流服務商（如信用卡、Line Pay）週期性匯入之款項與明細。
- 通路（Channel）：web 商城、內用（dine-in）、外帶/外送（未來）。

1. 角色與權限（MVP）
- 管理員（Admin）：可檢視全部報表、設定稅務與費率參數、匯出、對帳與備註。
- 財務（Finance）：可檢視、匯出與對帳；不可修改稅務與費率設定。
- 營運（Ops）：可檢視營運儀表（銷量、客單、活動成效）、部分匯出。

1. 資料模型（建議）
- orders（商城）、dine_orders（內用）：作為銷售來源，保留 pricing snapshot（參考 mall-spec、dine-in-spec、discount-campaign-spec）。
- payments / dine_payments：金流支付紀錄，含 method、amount、paid_at、reference、metadata。
- refunds（或以負向 payment 表示）：退款紀錄，含原因、關聯品項與金額、稅額還原。
- taxes：以 snapshot 或明細記錄單筆訂單/餐期之稅基與稅額。
- fees：金流手續費、平台費（可由設定計算後入快照）。
- payouts：金流撥款批次，欄位：id, provider, period_start, period_end, paid_at, amount, fee, reference, statement_url, metadata。
- payout_items：逐筆對應 payments/refunds 的對帳明細：payout_id, payment_reference, gross, fee, net。
- finance_adjustments（選擇性）：手工調整單，含原因與審核。
- 關聯：
  - orders.items 與 ingredients/分類以便產出商品/分類績效（參考 ingredients-usage-spec, mall-spec）。
  - discounts/coupons 的折抵金額於 snapshot.pricing 中可被彙總（參考 discounts/*）。

1. 報表與度量（MVP）
- 銷售總覽（Dashboard）：
  - 期間營收（含/未稅切換）、訂單數、客單價（AOV）、退款率、折扣損失、稅額、實收。
  - 通路分佈：web vs dine-in；門市/地點（若有）分佈。
  - 時間序列：日/週/月。
- 銷售明細（Sales Detail）：
  - 欄位：order_no/session_id、channel、status、date、subtotal、discount_total（活動/券拆解）、shipping、tax_total、total、paid/owed、payment_method。
- 產品與分類績效（Product/Category Performance）：
  - 依商品/SKU/分類彙總銷量、銷售額、折扣損失、退貨率、毛利（若提供成本）。
- 優惠與活動成效（Promotions Impact）：
  - 優惠券、折扣活動帶來之 GMV、使用率、折損、毛利影響；與無活動對照。
- 稅務報表（Tax Report）：
  - 期間稅基、稅額、稅率分佈；可匯出政府申報格式（CSV/Excel）。
- 金流對帳（Payment Reconciliation）：
  - 以 payout 對應 payment/refund，計算應收/已收/差異；列出無法對應項目與原因（匯率、小數誤差、手續費）。

1. 篩選與切片（Filters/Dimensions）
- 日期區間、通路（web/dine-in）、門市/地點、支付方式、訂單狀態、商品/分類、活動/券碼、會員屬性（等級/標籤）。
- 匯總維度：日/週/月、通路、門市、商品、分類、活動、券、支付方式。

1. 計算準則（Calculation Rules）
- 計價順序依「折扣活動規格」：單品特價/等級價 → 組合/加價購 → 滿件 → 滿額 → 優惠券 → 服務費（內用）→ 稅。
- AOV = 銷售額 / 訂單數；退款率 = 退款金額 / 銷售額。
- 稅務：依 snapshot 記錄之稅基/稅率計算，退款按原稅率還原。
- 手續費：可按支付方式的費率模型計算（固定 + 百分比），於支付時產生或於報表時即時計算。
- 貨幣與四捨五入：採用金額整數分（cents）；拆單/尾差允許 ±$1 的守恆規則（參考 dine-in-spec）。

1. 後台（Filament）UI/UX
- 導覽：
  - Reports（儀表/總覽、銷售明細、產品績效、促銷成效、稅務報表、對帳）。
  - Finance（撥款批次、手續費/費率設定、稅率設定、匯出工作）。
- 功能：
  - 快速篩選與保存查詢、表格可視化（趨勢圖/長條圖）、欄位顯示切換。
  - 匯出 CSV/Excel；大檔透過背景工作產生並提供下載。
  - 對帳頁匯入金流對帳單（CSV）→ 產生/更新 payouts 與 payout_items。
  - 權限：Admin 可編輯稅率/費率；Finance 可對帳與匯出；Ops 僅檢視。

1. 匯出與 API
- 匯出：
  - 銷售明細、稅務彙整、活動/券使用明細、對帳差異清單。
  - 檔名包含查詢條件與產生時間；欄位具備標題與資料型別一致性。
- API（參考）：
  - GET /api/reports/sales?from&to&channel
  - GET /api/reports/taxes?from&to&channel
  - GET /api/reports/payouts?period
  - POST /api/reports/payouts/import（上傳對帳單）
- 事件：
  - PayoutImported, PayoutReconciled, ReportExportRequested, ReportExportGenerated

1. 表單與驗證
- 報表查詢：日期必填且 from <= to；通路與門市選項需合法；匯出欄位需在允許清單。
- 稅率設定：百分比 0–100；生效起迄不可交疊；變更需審計記錄。
- 費率設定：固定費與百分比需為非負；依支付方式可設定上限與最小費。
- 對帳匯入：檔案格式/欄位需符合提供者模板；重複 reference 拒收或合併策略需明確。

1. QA 驗收標準
- 儀表板各數據與明細可互相對勾（總額 = 明細彙總）；小數與四捨五入符合規則。
- 稅務報表與退款稅額還原正確；跨通路（web/dine-in）與拆單情境正確計入。
- 匯出檔含欄位標頭且與畫面呈現一致；大資料量以背景任務生成成功。
- 對帳：能成功匯入對帳單、產生 payout 與明細，並與本地 payments/refunds 完成配對；差異報表列出未配對或金額不符項。

1. 非功能性需求（NFR）
- 效能：
  - 報表查詢 P95 < 200ms（以快取與預聚合支援）；大區間匯出以 Queue 處理並在 10 分鐘內完成 10 萬列。
- 可用性：
  - 清晰的篩選與圖表；欄位說明與計算說明可檢視；日期/時區一致。
- 可觀測性：
  - 記錄每次匯出與對帳操作；對重跑與回溯有審計線索。
- 安全：
  - 僅授權角色可存取；匯出檔具時效性簽名 URL；敏感資訊遮罩（如顧客個資）。

1. 風險與緩解
- 規則/順序錯誤導致金額不一致 → 以 snapshot.pricing 為唯一真實來源，並在文件中明示計算順序；提供校驗腳本與 QA 測例。
- 金流對帳差異 → 建立多來源映射與容錯（四捨五入、公差）；提供手動調整與註記流程。
- 大資料量效能 → 使用資料表索引、預聚合/物化檢視（未來）、快取層，並以背景匯出。

1. 與其他規格的整合
- 商城：docs/guides/mall-spec.md
- 內用：docs/guides/dine-in/dine-in-spec.md
- 預約：docs/guides/reservations/reservation-spec.md（押金抵扣對報表的處理）
- 優惠券：docs/guides/coupon/coupon-spec.md（券損彙整）
- 折扣活動：docs/guides/discounts/discount-campaign-spec.md（計價順序與折損）
- 客戶：docs/guides/customer/customer-spec.md（分眾/會員等級分析）
- 後台：docs/guides/backstage/backstage-spec.md（Filament 導覽與權限）

1. 未來擴充
- 多門市與多幣別彙總、成本/毛利（COGS）與庫存跌價評估。
- 自動化稅務申報整合、電子發票對帳。
- 支援 AB 測試與促銷投報（ROI）模型、歸因分析。
