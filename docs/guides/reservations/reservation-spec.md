# 預約訂位規格書（Reservations Spec)

版本：v1.0
狀態：初版（MVP）
最後更新：2025-10-03

1. 目的（Purpose）
- 建立「預約訂位」在台南小吃商城/門市中的一致性流程與資料結構，支援顧客事先訂位、準點到店、與現場內用（Dine-in）流程無縫銜接。
- 降低尖峰排隊壓力、提升翻桌率與顧客體驗，並與顧客偏好/過敏、折扣券、後台管理保持一致整合。

1. 範圍（Scope）
- 涵蓋：可訂時段規劃、席次容量與桌台指派策略、線上/電話/現場代訂通路、候補/等候名單、押金與違約（遲到/未到）規則、提醒通知、到店報到與交接內用餐期。
- 不含：內用點餐與出餐（詳見 [dine-in-spec.md](../dine-in/dine-in-spec.md)）。

1. 名詞定義
- 訂位（Reservation）：顧客事先預約於特定日期時間到店使用座位的請求。
- 時段（Timeslot）：可供預約的固定時間窗口（例：17:00、17:30）。
- 容量（Capacity）：在單一時段可接受的預約人數或桌數上限。
- 保留/暫鎖（Hold）：在確認前暫時鎖住名額以防超賣的短暫狀態。
- 候補（Waitlist）：容量用罄時，登記候補以便有空位時遞補。
- 押金（Deposit）：防止未到或臨時取消的預收金，依規則退還或抵單。

1. 角色與權限（最小可行）
- 顧客（Customer）：建立/查詢/取消訂位、管理聯絡資訊與備註（過敏/嬰兒座椅等）。
- 櫃台/客服（Staff）：代客建立/修改/取消、調整時段容量、處理押金例外與退款。
- 管理員（Admin）：配置營業日曆、可訂時段與容量、取消與遲到政策、通知模板、報表。

1. 資料模型（建議）
- reservation_calendars：id, location_id nullable, name, timezone, business_days json, lead_time_min, cutoff_minutes, created_at
- reservation_timeslots：id, calendar_id, date, time, capacity_total, capacity_held, capacity_confirmed, overbook_limit nullable, metadata json
- reservations：id, user_id nullable, calendar_id, timeslot_id nullable, date, time, party_size, name, phone, email nullable, notes, status enum{'pending','held','confirmed','checked_in','cancelled','no_show'}, hold_expires_at nullable, source enum{'web','app','phone','walk-in'}, table_preference json（靠窗/高腳/輪椅）, allergens json, created_at, updated_at, metadata json
- reservation_tables：id, reservation_id, table_id, assigned_at
- reservation_deposits：id, reservation_id, amount, currency, status enum{'authorized','captured','refunded','void'}, provider enum{'cash','card','line-pay','apple-pay'}, reference, created_at
- reservation_blackouts：id, calendar_id, date_start, date_end, reason, created_at
- reservation_waitlists：id, calendar_id, date, time, party_size, name, phone, notes, status enum{'active','notified','converted','cancelled'}, created_at
- 關聯：
  - 與內用：check-in 成功後建立 dine_sessions 並鏈到 reservation_id（於 dine-in-spec 交接）。
  - 與顧客：若已登入，連結 user_id 並套用過敏/不吃提醒（參考 customer-spec.md、customer-allergens-spec.md、customer-dislikes-spec.md）。

1. 流程（Flow）
6.1 查詢與暫鎖（Search & Hold）
- 顧客輸入日期、人數 → 查詢 reservation_timeslots 可用容量。
- 選擇時段 → 建立 reservations(status=held) 並遞增 capacity_held，設定 hold_expires_at（如 10 分鐘）。
- 候補：若容量不足，提供加入 reservation_waitlists。

6.2 確認（Confirm）
- 於 hold 有效期內填寫聯絡資訊、備註（備嬰兒椅/過敏），必要時支付押金。
- 成功後：status=confirmed，調整 timeslot capacity：held 減一、confirmed 加一；發送確認通知。

6.3 提醒（Reminder）
- T-24h、T-2h 透過 Email/SMS/LINE 發送提醒與遲到政策；支援一鍵取消（至 cutoff 前）。

6.4 到店報到（Check-in）與交接內用
- 到店掃描「訂位 QR」或出示手機號 → staff 檢索 reservation 並標記 checked_in。
- 系統建立 dine_sessions（table 指派策略見 7）並串接內用流程（點餐/出餐/結帳）。

6.5 取消與未到（Cancel/No-show）
- 顧客於 cutoff_minutes 前可自行取消，押金依政策全退或部分退。
- 遲到寬限（grace period）後仍未報到 → 標記 no_show，押金依政策沒收，並釋放席次。

1. 桌台與容量分配（MVP）
- 容量模型：
  - 單純容量：每時段僅控管 party_size 總人數或筆數。
  - 桌型匹配（未來）：依 tables.seats 與偏好做最佳化指派。
- 指派策略：
  - 先小後大：優先指派最接近 party_size 的桌台以提升翻桌率。
  - 同區域聚合：相同時段盡量集中相鄰區域以利出餐與動線。
- 保留政策：
  - hold_expires_at 過期自動釋出 capacity_held。
  - overbook_limit 可設定小幅超賣（例如 +1 筆），高峰時需審慎使用。

1. 計費與押金（MVP）
- 條件：僅特定日期/時段/人數門檻需押金（例：假日晚餐、≥6 人）。
- 金額：固定金額或每人金額；可於內用結帳時全額抵用。
- 流程：
  - Confirm 前授權/收款；取消或 no_show 依政策自動退款/沒收。
  - 與折扣券不衝突；抵用發生在 dine_orders 結帳階段（參考 coupon-spec.md）。

1. 表單與驗證（建議）
- 查詢：date（必填且在可訂營業日內）、party_size（正整數，1..N）。
- 確認：name、phone（E.164）、email（選填）、備註長度 <= 200；過敏/嬰兒椅為結構化欄位。
- 政策：需勾選取消/遲到政策同意；押金條款需明示。

1. 通知（範本）
- 確認通知：店別、日期時間、地址、遲到寬限、取消方式、押金條款、過敏提醒。
- 提醒通知：重述重點、到店路線、停車資訊、過敏再提醒。
- 變更/取消通知：更新後的詳細、退款與抵用說明。

1. API 與事件
- API：
  - GET  /api/reservations/availability?date=YYYY-MM-DD&party_size=4
  - POST /api/reservations/hold {date,time,party_size}
  - POST /api/reservations/confirm {reservation_id, contact, deposit}
  - POST /api/reservations/{id}/cancel
  - POST /api/reservations/{id}/check-in
- 事件：
  - ReservationHeld, ReservationConfirmed, ReservationCancelled, ReservationCheckedIn, ReservationNoShow, WaitlistJoined, WaitlistNotified, DepositCaptured, DepositRefunded

1. 後台（Filament）
- 日曆視圖：按日/週檢視時段負載、黑名單（blackouts）、異常。
- 設定：
  - 營業日曆與可訂時段（含不同區/店）
  - 容量與 overbook、hold 時長、cutoff/寬限
  - 押金條件與金流設定、通知模板
- 作業：代訂/改期/取消、候補通知、押金例外處理與備註。

1. 驗收標準（QA）
- 可查詢可訂時段並成功建立 hold，再於期限內完成 confirm；逾期自動釋出。
- 提醒通知按設定時點推送；取消/改期遵循 cutoff 與退款規則。
- 到店 check-in 可順利交接至 dine-in，建立餐期並指派桌台。
- 邊界：高併發下容量不重覆超賣；no_show 與押金結算正確。

1. 非功能性需求（NFR）
- 效能：
  - 可用容量查詢 P95 < 150ms（按日快取 timeslots 彙總）。
  - 高併發下以資料庫行鎖/樂觀鎖控制 held/confirmed 原子性。
- 可用性：
  - 行動優先、多語系日期格式；清楚呈現政策與費用。
- 可觀測性：
  - 事件化所有狀態轉換；儀表板顯示當日負載、轉換率、no_show 率。
- 安全：
  - 防止機器人惡意鎖位（Captcha/速率限制）；敏感聯絡資訊遮罩。

1. 風險與緩解
- 超賣與雙重預訂 → 嚴格的 hold/confirm 原子操作與過期清理；高併發測試。
- 大量未到（no_show） → 動態押金策略與黑名單；候補自動補位。
- 法規與退款爭議 → 清晰條款、操作留痕與金流對帳。

1. 與其他規格的整合
- 內用：check-in 後建立 dine_sessions 並帶入 party_size 與偏好。參考 guides/dine-in/dine-in-spec.md。
- 顧客：沿用顧客過敏/不吃偏好，於通知與報到時提示。參考 guides/customer-spec.md、customer-allergens-spec.md、customer-dislikes-spec.md。
- 優惠券與押金：押金可於內用結帳抵扣；優惠券僅於點餐結帳階段生效。參考 guides/coupon/coupon-spec.md。
- 後台：以 Filament 管理日曆、時段、押金、黑名單與報表。參考 guides/backstage/backstage-spec.md。

1. 未來擴充
- 智慧排位：結合桌台圖與演算法（最佳化併桌/拆桌）
- 線上改期與加人頭流程、自動同步容量
- 與外部平台（Google/Line 預約）串接與雙向同步
