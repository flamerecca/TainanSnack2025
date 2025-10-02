# 內用規格書（Dine-in Spec）

版本：v1.0
狀態：初版（MVP）
最後更新：2025-10-03

1. 目的（Purpose）
- 規範「內用（Dine-in）」營運流程與系統整合，支援桌台/座位管理、QR 自助點餐、併單/拆單、出餐與叫號、服務費與低消、結帳與發票、以及與外帶/外送的區別。
- 與商城前台（mall）、顧客資料（customer）、食材與過敏避險（ingredients-usage）、客服（customer-service）與後台（Filament）一致整合。

1. 範圍（Scope）
- 涵蓋：場地/桌台資料模型、座位/翻桌流程、內用點餐（含 QR 與服務人員代點）、出餐與叫號/KDS、結帳（分帳/合併）、服務費/低消、折扣券與活動、稅務與發票、例外處理與售後。
- 不含：預約訂位。

1. 名詞定義
- 區域（Zone/Area）：店內空間區塊（室內 A 區、吧台、戶外）。
- 桌台（Table）：可供一組客人使用的座位單位；含座位數、狀態。
- 餐期（Session/Turn）：一組客人自入座至離席的時間段。
- 併單（Merge Tabs）：同桌多個開單合併為一筆帳。
- 拆單（Split Bill）：一筆帳拆為多筆結帳（AA、品項拆分、金額比例）。
- QR 自助點（Self-ordering）：桌上 QR 進入專屬桌台菜單自行加點。
- KDS：Kitchen Display System，後廚出餐看板。

1. 角色與權限（最小可行）
- 候位/帶位（Host）：建立/關閉餐期、安排桌台與換桌。
- 服務人員（Waiter）：開單、代客加點、標記出餐、申請折扣與例外。
- 後廚（Kitchen）：查看待製作/已完成，標記出餐。
- 收銀（Cashier）：計算服務費/低消、套用折扣券、拆單/併單、結帳開立發票。
- 管理員（Admin）：配置菜單、稅率、服務費、桌台與區域、營業時間、KPI 與報表。

1. 資料模型（建議）
- areas：id, name, display_order, is_active, created_at
- tables：id, area_id, code（桌號）, seats, status enum{'idle','occupied','cleaning','reserved'}, attributes json（靠窗/吧台/輪椅友善）
- dine_sessions：id, table_id, started_at, ended_at nullable, party_size, waiter_id nullable, status enum{'seated','ordering','serving','closed','abandoned'}, metadata json
- dine_orders：id, session_id, channel enum{'qr','staff'}, note, subtotal, service_fee, discount_total, tax_total, total, status enum{'open','settled','void'}, snapshot json（菜單與稅率快照）
- dine_order_items：id, order_id, product_id, sku_id nullable, name, price, qty, amount, options json（加料/去料/辣度）, allergens json, status enum{'pending','in_kitchen','ready','served','void'}
- dine_payments：id, order_id, method enum{'cash','card','line-pay','apple-pay','coupon'}, amount, paid_at, reference, metadata json
- table_events：id, table_id, type enum{'seat','move','merge','split','close'}, session_id, payload json, created_at
- 關聯：products/ingredients 參照既有商城資料，price/tax/ingredients 於 snapshot 入單。

1. 流程（Flow）
6.1 帶位與開桌
- Host 選區域與空桌 → 設定人數 party_size → 建立 dine_sessions(seated) → 產生桌台 QR 邏輯綁定 session。
- 若使用固定桌上 QR，掃描後由系統檢查 table 狀態：idle → 建立新 session；occupied → 進入該 session 的點餐頁。

6.2 點餐（QR/服務人員代點）
- QR：顧客以手機開啟桌台專屬頁（可訪客身分）。加入品項時，執行 ingredients 過敏/不吃避險提示（參考 ingredients-usage-spec.md）。
- 代點：Waiter 以後台/平板代客加點，支援快速選、口味選項與備註。
- 下單後產生 dine_orders 與 dine_order_items：items 狀態 pending → in_kitchen（轉交後廚）。

6.3 出餐與叫號/KDS
- 廚房在 KDS 檢視 pending → in_kitchen → ready；前場標記 served。
- 若採叫號制，顯示區域/桌號/叫號號碼。

6.4 加點、併單與換桌
- 加點：同 session 新增或對既有 open 訂單追加。
- 併單：多筆 dine_orders 合併計算；保留原 item 來源紀錄。
- 換桌：更新 session.table_id，記錄 table_events。

6.5 結帳與拆單
- 計算 subtotal → 套用服務費（例如 10%）與低消（每人最低消費，差額補足）→ 套用折扣券/活動 → 稅額 → total。
- 拆單模式：
  - 平均 AA：total / N
  - 指定品項：選取 item 分配到子帳
  - 自訂金額：依金額比例拆分（四捨五入處理與尾差規則）
- 支付：現金/信用卡/行動支付/券；部分支付可多筆混合。
- 發票：依地區法規設定（電子/紙本）。

6.6 翻桌與清潔
- 結帳完成 → session 標記 closed → table 狀態 cleaning → 完成清潔 → idle。

1. 計費規則（MVP）
- 服務費：可設定百分比與是否四捨五入到整元、是否含稅前或後計算。
- 低消：以 party_size * per_person_minimum 計；不足差額補足，差額不參與折扣券折抵（可設定）。
- 折扣券：通用商城 coupon 規則，新增「限內用」與「排除內用」篩選條件。參見 guides/coupon/coupon-spec.md。
- 稅：依地區稅法；於 snapshot 固定當下稅率。

1. 與商城/資料整合
- 顧客（Customer）：若顧客登入，將過敏/不吃偏好套用到點餐提醒；未登入則依訪客臨時偏好。參考 guides/customer-spec.md、customer-allergens-spec.md、customer-dislikes-spec.md。
- 食材與避險：下單時將 ingredients 與過敏比對結果寫入 dine_orders.snapshot/allergens。
- 後台（Filament）：提供 Areas/Tables/Service Settings 管理、KDS 與前場看板。參考 guides/backstage/backstage-spec.md。
- 報表：桌台翻桌率、平均停留、客單、服務費貢獻、低消補差比、加點率。

1. 表單與驗證
- 建立/編輯桌台：code 必填唯一；seats 為正整數；status 合法值。
- 加點：qty >= 1；選項（辣度/加料）遵循菜單定義；過敏提示需顯示且可追溯。
- 結帳：拆單各子帳金額合計需等於 total，允許 ±$1 尾差規則。

1. API 與事件
- API：
  - POST /api/dine/sessions {table_id, party_size}
  - POST /api/dine/sessions/{id}/orders
  - POST /api/dine/orders/{id}/items
  - PUT  /api/dine/items/{id}/status {ready|served|void}
  - POST /api/dine/orders/{id}/merge
  - POST /api/dine/orders/{id}/split
  - POST /api/dine/orders/{id}/payments
  - POST /api/dine/sessions/{id}/close
- 事件：
  - TableSeated, TableMoved, OrderPlaced, ItemRoutedToKitchen, ItemReady, ItemServed, BillMerged, BillSplit, BillSettled, TableCleaned

1. QA驗收標準
- 能開桌、加點、出餐、結帳、翻桌全流程走通。
- 服務費/低消計算正確；拆單尾差處理符合規則。
- QR 自助點餐與代點共存，KDS 狀態同步無誤。
- 過敏/不吃提示在內用點餐也會出現且記錄於 snapshot。

1. 非功能性需求（NFR）
- 效能：
  - 桌台列表與狀態看板 P95 < 150ms；KDS 更新延遲 < 1s。
- 可用性：
  - QR 自助頁行動優先；離線/網路不穩時重送機制。
- 可觀測性：
  - 事件化記錄餐期與出餐節點；建立翻桌率與加點率指標。
- 安全：
  - 桌台 QR token 具時效與綁定 session；避免跨桌互相點單。

1. 風險與緩解
- 高峰期網路/裝置不穩 → 本地緩存與重送、KDS 重試；提供紙本備援單。
- 過敏資訊遺漏 → 強化菜單標示、下單時必讀提醒與記錄。
- 拆單計算複雜 → 提供三種模式與清楚的尾差規則，並在 UI 顯示分配明細。

1. 未來擴充
- 訂位/候位系統整合、桌台動態優化排位。
- 智慧推薦加點（依餐期進度與偏好）。
- 多門市統一監控與跨店支援。
