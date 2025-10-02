# 前端畫面技術規格（Frontend UI Technical Specification）

版本：v1.0
狀態：初版（MVP）
最後更新：2025-10-03

1. 目的（Purpose）
- 定義商城（Web/PWA）與門市相關前端畫面與互動的技術落地方式，確保與既有規格（Mall、Ingredients、Coupons/Discounts、Combos、Dine-in、Reservations、Backstage）一致。
- 作為工程與設計的共同依據，涵蓋技術棧、檔案與元件結構、狀態管理、表單驗證、可近用性、效能與測試策略。

1. 範圍（Scope）
- 涵蓋：
  - 技術棧：Laravel 12、Livewire v3、Volt v1（單檔元件）、Flux UI Free、Tailwind v4、Vite。
  - 畫面結構與導覽、共用 Layout 與主題（深/淺色）。
  - 頁面與元件規劃：首頁、列表、商品詳情、購物車、結帳、會員中心、登入/註冊、訂單詳情、客服表單；Dine-in/Reservations 專用頁。
  - 表單驗證、錯誤顯示、可近用性（a11y）、i18n、多時區。
  - 效能優化與 PWA（可選）、分析事件、錯誤追蹤。
  - 測試與驗收：Pest v4（含瀏覽器測試）。
- 不含：Backstage（見 specs/backstage/backstage-tech-spec.md）。

1. 技術棧（Stack）
- Laravel 12：精簡結構；中介層設定於 bootstrap/app.php。
- Livewire 3：
  - 命名空間：App\Livewire；佈局預設 components.layouts.app。
  - 雙向綁定：wire:model 預設延遲；即時更新使用 wire:model.live。
  - 事件：$this->dispatch() 取代 emit。
- Volt v1：
  - 單檔元件（.blade.php 內含 PHP 區塊與模板）。
  - 適合頁級與複合互動場景（商品詳情、套餐配置、結帳步驟）。
- Flux UI Free：
  - 可用元件：avatar, badge, brand, breadcrumbs, button, callout, checkbox, dropdown, field, heading, icon, input, modal, navbar, profile, radio, select, separator, switch, text, textarea, tooltip。
  - 優先採用 Flux 元件，無則以 Blade/HTML + Tailwind v4 實作。
- Tailwind CSS v4：
  - 以 @import "tailwindcss" 方式引入；使用 v4 替代方案（如 text-ellipsis、bg-black/50 等）。
- Vite：開發/打包；需在生產前執行 npm run build。

1. 檔案與目錄結構（Conventions）
- 佈局（layouts）：resources/views/components/layouts/app.blade.php（預設），可加入 <header>、<footer>、<main> 區塊。
- 共用區塊（partials）：resources/views/components/partials/*（導覽列、頁尾、麵包屑、快訊條）。
- Volt 頁級元件：resources/views/livewire/pages/**/*（或 resources/views/pages/** 視專案慣例）。
- 共用元件（Livewire/Blade）：resources/views/components/ui/**/*，以職責命名（如 product-card、price-badge、ingredient-badges、allergen-alert）。
- 風格變數：resources/css/app.css（Tailwind 配置與自訂 utilities）。

1. 導覽與頁面（IA + Routing）
- 首頁（/）：焦點商品、活動 Banner、分眾引導（粥/米食/湯品）。
- 類別列表（/c/{slug}）：篩選條件（價格、份量、加熱方式、過敏避險）。
- 商品詳情（/p/{slug}）：媒體、規格選擇、食材/過敏標示、加購、套組入口；加入購物車。
- 購物車（/cart）：項目列表、數量調整、優惠券輸入、折扣拆解、過敏/不吃提示。
- 結帳（/checkout）：
  - 步驟化 UI：地址/配送 → 支付 → 確認。
  - 強提醒：命中過敏群組需顯示強提醒並需勾選「已知悉」。
- 訂單完成（/orders/{no}）：摘要、出貨時程、客服連結。
- 會員中心（/me）：基本資料、偏好/過敏、訂單列表與詳情、生日設定。
- 客服表單（/support/new）：分類、通路、附件；提交後顯示工單編號。
- Dine-in QR（/dine/{table|session}）：桌台專屬菜單、加點與狀態。
- 訂位（/reservations）：查詢可用時段、建立 hold、確認與提醒。

1. UI/UX 規範（Components & Patterns）
- 佈局：
  - 使用 components.layouts.app 作為基底包裹 @yield('content') 或 slot。
  - 導覽列：<flux:navbar>；行動端以抽屜呈現。
- 按鈕與表單：
  - 優先使用 <flux:button>、<flux:input>、<flux:select>、<flux:checkbox>、<flux:switch>；
  - 表單欄位以 <flux:field> 包裹描述/錯誤訊息；
  - Loading 與禁用：wire:loading.attr="disabled"，並提供 spinner 標示。
- 通知/提示：
  - 過敏強提醒：<flux:callout variant="danger">；不吃提醒：variant="warning"；
  - 成功/錯誤提示使用 callout 或 toast（若有）。
- 列表與卡片：
  - product-card：圖、名稱、價格、等級價徽章、過敏標記；
  - 篩選面板使用 <flux:dropdown> 或側欄 <flux:modal>。
- 無障礙（a11y）：
  - 所有互動元件具備 aria-label；鍵盤可導覽；焦點可見；顏色對比遵循 WCAG AA。
- 黑/白主題：
  - 支援 dark: 前綴；主背景、文字與邊界色彩以 CSS 變數集中管理。

1. 狀態管理與資料流（State & Data Flow）
- State 在伺服器端（Livewire）為主，UI 反映 state；
- wire:model.live 用於即時輸入（如篩選、搜尋、套餐選項）；
- 計價流程：
  - 客戶端僅呈現；所有價格由後端計算（折扣活動/優惠券/套餐/稅/服務費）。
  - Livewire 動作呼叫伺服器計算，回傳 pricing breakdown 與快照。
- 事件：
  - 使用 $this->dispatch('cart-updated') 等事件觸發 UI 更新；
  - 前端可監聽 livewire:init 設定 419 逾時回應。

1. 表單與驗證（Forms & Validation）
- 原則：以 Form Request（伺服器端）為主，前端配合即時提示；
- 欄位錯誤顯示：在 <flux:field> 中顯示 $errors->first('field')；
- 常見規則：
  - 地址：姓名/電話/地址必填；電話以 E.164；郵遞區號格式；
  - 偏好/過敏：多選 ingredients；長度限制；
  - 優惠券：代碼格式、有效期、通路與範圍；
  - 訂位：日期、時段、party_size 正整數；
  - 內用：點餐 qty ≥ 1；選項在允許清單內。

1. 效能與最佳化（Performance）
- P95 目標（參考各規格）：
  - 商品列表 < 200ms、詳情 < 250ms、ingredients 搜尋 < 120ms；
  - Dine-in 看板/狀態更新 < 1s。
- 技術策略：
  - Eager loading 避免 N+1；
  - 分頁/Infinite scroll（必要時）；
  - 圖片以現代格式與尺寸；
  - 重要互動使用懶載入（defer）與骨架（skeleton）。
- PWA（可選）：
  - 安裝提示、離線快取基本資源；
  - 重送策略（內用網路不穩定場景）。

1. 可觀測性與分析（Observability & Analytics）
- 事件化：
  - View/Click/Cart/Checkout 重要節點以後端事件紀錄；
  - 錯誤與 JS 例外以 browser logs 蒐集（Boost 工具）。
- 追蹤：
  - 如需第三方分析/標籤管理，透過同意與 config 控制載入，避免個資外洩。

1. 安全與隱私（Security & Privacy）
- 不在前端硬編碼敏感設定；
- PII 局部遮罩顯示（如訂單詳情的電話/地址）；
- 表單防護：CSRF、速率限制（後端）、Captcha（訂位鎖位）。

1. 測試策略（Testing）
- Pest v4：
  - Feature：頁面可載入、正確元件出現（assertSeeLivewire）、表單驗證錯誤顯示；
  - Browser：
    - 結帳避險：加入含過敏 SKU → 結帳 → 應顯示強提醒並需勾選才可繼續；
    - 優惠券：輸入代碼 → 應顯示折扣拆解；
    - 套餐：變更選項 → 價格與過敏提示即時更新；
    - Dine-in：QR 頁加點 → KDS 狀態更新（可檢查 UI 標示）。
- 效能 Smoke：關鍵頁 P95 門檻驗收。

1. 無障礙與多語系（a11y & i18n）
- 語意化標記：<main>、<nav>、<section>、<button>、<label> 正確使用；
- 表單關聯：for/id 與 aria-describedby；
- 鍵盤導覽與焦點管理：Tab 序與焦點圈；
- i18n：字串集中於 resources/lang/*；日期/貨幣/時區以後端轉換。

1. 與其他模組整合（Integrations）
- Ingredients 與避險：
  - 在商品詳情/購物車/結帳彙整 ingredients 與 allergen groups 顯示；
  - 命中過敏顯示強提醒（不可跳過），命中不吃顯示次提醒；
  - 將結果寫入 order/cart item 的 allergens 與 snapshot（後端）。
- Coupons / Discount Campaigns：
  - 由後端回傳 pricing breakdown；前端呈現各層折抵與來源；
  - 嚴禁前端自行計價。
- Combos：
  - 套餐配置器使用 Volt 單檔元件；slot 選擇、extra price、即時計算與提示；
  - 過敏提示隨選項同步更新。
- Dine-in：
  - 桌台/餐期 UI 與狀態顯示；合併/拆單入口；
  - 服務費與低消顯示策略一致。
- Reservations：
  - 查詢可用時段、暫鎖（hold）、確認與提醒視覺化；
  - 視窗/黑名單日期清楚呈現；
  - 成功 check-in 後提示已建立餐期並導向桌台頁。

1. 可重用元件清單（MVP）
- ui/product-card.blade.php
- ui/price-badge.blade.php（支援等級價/特價顯示）
- ui/ingredient-badges.blade.php（含 may_contain 標示）
- ui/allergen-alert.blade.php（danger/warning 兩種）
- ui/quantity-stepper.blade.php（+/-）
- ui/coupon-input.blade.php（輸入與回饋）
- ui/pricing-breakdown.blade.php（分層折抵顯示）
- ui/checkout-steps.blade.php（步驟 UI）
- ui/tablet-navbar.blade.php（行動導覽）

1. QA 驗收標準
- 頁面導覽完整：首頁 → 類別 → 詳情 → 購物車 → 結帳 → 完成；
- 過敏/不吃提醒流程正確，無法略過強提醒；
- 優惠券與折扣活動拆解正確、總額守恆（允許 ±$1 尾差於內用拆單）；
- 內用與訂位頁面流程通；
- 深/淺色主題切換可用；
- a11y 基本通過（鍵盤導覽、對比、標籤）。

1. 非功能性需求（NFR）
- 效能：符合前述 P95 目標；
- 可用性：行動優先、清楚的錯誤與狀態；
- 可觀測性：核心互動事件化；
- 安全：不在前端計價、不暴露敏感設定；CSRF 與速率限制配合。

1. 風險與緩解
- 前後端計價不一致 → 前端僅呈現後端計算結果；建立整合測試與視覺驗收。
- 高峰期互動延遲 → 介面 skeleton 與 optimistic UI（僅顯示，不改動實際金額）。
- 多規格/套餐複雜度 → 模組化元件與 Volt 單檔模式，建立 Story/範例頁（內部）。

1. 交叉連結（Cross References）
- 商城總體規格：[mall-spec.md](../../guides/mall-spec.md)
- 食材使用規格：[ingredients-usage-spec.md](../../guides/ingredients-usage-spec.md)
- 優惠券規格：[coupon-spec.md](../../guides/coupon/coupon-spec.md)
- 折扣活動規格：[discount-campaign-spec.md](../../guides/discounts/discount-campaign-spec.md)
- 套餐規格：[combo-spec.md](../../guides/combos/combo-spec.md)
- 內用規格：[dine-in-spec.md](../../guides/dine-in/dine-in-spec.md)
- 預約規格：[reservation-spec.md](../../guides/reservations/reservation-spec.md)
- 後台技術規格：[backstage-tech-spec.md](../backstage/backstage-tech-spec.md)
