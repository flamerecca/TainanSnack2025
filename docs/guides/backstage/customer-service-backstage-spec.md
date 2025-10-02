# 後台客服管理系統規格書（Customer Service Backstage Spec）

版本：v1.0
狀態：初版（MVP）
最後更新：2025-10-03

1. 目的（Purpose）
- 在後台（Filament）提供一套工單導向的客服管理系統，支援多渠道整合（Web 表單、Email、電話、LINE/社群）、分類與優先級、SLA 管控、巨集與回覆模板、內部協作、與訂單/內用/預約資料串接。

1. 範圍（Scope）
- 涵蓋：工單建立/查詢/指派/升級、分類與標籤、優先級與 SLA、狀態機、內部與外部留言、附件管理、巨集（Macros）與回覆模板（Canned Replies）、排班與權限、報表與匯出、與 Mall/Orders/Dine-in/Reservations/Ingredients 整合。
- 不含：外部全通路客服平台（如完整社群整合），若需將以 webhook/API 介接另立文件。

1. 名詞定義（Terms）
- 工單（Ticket）：一筆來自顧客或內部轉介的問題/申訴/請求。
- 分類（Category）：問題主題（出貨延誤、缺漏、過敏、溫層、退款、建議）。
- 優先級（Priority）：P1（緊急）、P2（高）、P3（中）、P4（低）。
- 巨集（Macro）：可一鍵套用的流程動作與回覆模板組合。
- 內部註記（Internal Note）：僅員工可見的交辦/討論內容。

1. 角色與權限（MVP）
- 客服專員（Agent）：檢視/回覆被指派工單，新增內部註記、套用巨集與模板、上傳附件、變更狀態。
- 客服主管（Lead）：可重新指派/升級、編輯分類/優先級、設定 SLA、建立與管理巨集與模板、檢視報表。
- 管理員（Admin）：具最高權限，管理使用者/群組、排班、敏感資料遮罩策略、匯出。
- 其他協作角色：倉儲、廚房、金流/財務、門市；可透過提及/交辦子任務參與但無對外回覆權。

1. 資料模型（建議）
- tickets：id, number, subject, description, channel{'web','email','phone','line','system'}, category_id, priority{'P1','P2','P3','P4'}, status{'new','open','pending_customer','pending_internal','on_hold','resolved','closed'}, sla_policy_id nullable, first_response_at, resolved_at, due_at, order_id nullable, dine_order_id nullable, reservation_id nullable, user_id nullable, customer_name, customer_contact json, tags json, assignee_id nullable, group_id nullable, created_by, metadata json, created_at, updated_at
- ticket_messages：id, ticket_id, user_id nullable, is_internal bool, body, attachments json, via{'web','email','system'}, created_at
- ticket_attachments：id, ticket_id, path, filename, size, mime, uploaded_by, created_at
- ticket_audits：id, ticket_id, actor_id, action, payload json, created_at（指派、變更分類/優先級/狀態、套用巨集等）
- categories：id, name, description, display_order, is_active
- sla_policies：id, name, channels[], categories[], priority_scope[], first_response_minutes, resolution_minutes, business_hours json, paused_on_wait_customer bool
- macros：id, name, actions json（如 set_status, set_priority, set_category, add_tags[], add_internal_note, reply_template_id, create_refund_request 等）
- reply_templates：id, name, locale, channel, subject, body, variables json（order_no, customer_name, refund_amount 等）
- ticket_tasks（可選）：id, ticket_id, assignee_id, role{'warehouse','kitchen','finance','store'}, subject, status{'open','done','cancelled'}, due_at

關聯：
- 與 mall 訂單、內用訂單、預約：以 order_id / dine_order_id / reservation_id 連結，支援直接拉取快照（ingredients、過敏、配送/餐期資訊）。
- 與顧客：user_id 連結會員；未登入則保存顧客聯絡資訊於 customer_contact。

1. 狀態機（建議）
- new → open（受理）
- open → pending_customer（等待顧客回覆）或 pending_internal（等待內部）或 on_hold（外部依賴）
- pending_* → open（回覆後重啟）
- open → resolved（問題解決，等待關閉）
- resolved → closed（自動或手動關閉）
- 任意狀態 → reopened（顧客回覆或主管重開）

1. SLA 與排班
- SLA 計時：依 sla_policies 的時段（business_hours）計算；pending_customer 時可暫停計時（可設定）。
- 告警：距離首次回覆/解決時限前 N 分鐘發出提醒；逾時標記紅色並推播主管。
- 排班與群組：agents 以 group 分組（早/晚班、門市/總部）；新單可依分類/通路/門市輪派或規則分派。

1. 典型流程（SOP）
- 出貨延誤：
  - 標記 Category=delay，Priority P2，套用「延誤致歉+更新時程」模板；同步建立 ticket_task 給倉儲；更新 Order 物流資訊後回覆顧客。
- 缺漏：
  - 驗證出貨單與庫存 → 若成立，建立補寄或退款子流程（觸發 RefundRequest 事件）；更新 ticket 備註並回覆。
- 過敏：
  - 讀取訂單 ingredients 快照與顧客過敏紀錄；評估風險與補償方案；使用「過敏關懷」模板。
- 溫層/變質：
  - 收集照片/影片附件，標記批次/物流商；建立內部 CAPA（矯正預防）子任務。
- 退款/退費：
  - 依客服規格書之政策檢核；產生退款請求（交 Finance），狀態同步回工單並通知顧客。

1. 後台（Filament）UI/UX
- 導覽：
  - Tickets（全部、我的、待回覆、逾時、待客回、待內部）、Queues（分類/優先級/通路）、SLA、Macros、Templates、Reports、Settings。
- 工單清單：
  - 篩選：狀態、分類、通路、優先級、SLA 是否逾時、指派對象、建立時間。
  - 欄位：ticket number、subject、customer、channel、category、priority、status、SLA 倒數、assignee、updated_at。
- 工單詳情：
  - 左側訊息串（外部/內部分色）、附件、快捷插入模板；右側顧客卡（姓名/聯絡/會員/過敏/不吃）、訂單/內用/預約摘要、ingredients 與過敏快照、操作面板（分類、優先級、指派、標籤、巨集）。
- 快捷：@提及 同事、#插入模板、/套用巨集；支援片段儲存與常用回覆。
- 權限：內部註記與敏感資料（電話/地址/Email 部分遮罩）需角色權限方可查看完整。

1. 報表與匯出
- KPI：
  - 受理量、新增量、結案量、FCR（一次解決率）、AHT（平均處理時長）、TTR、SLA 達標率。
  - 按分類/通路/門市/商品/活動 切片；交叉顯示退款金額、重工成本。
- 匯出：CSV/Excel，支援條件保存與背景匯出；檔名含條件與產生時間。

1. API 與事件（參考）
- API：
  - POST /api/tickets {subject, description, category, channel, contact, order_no?}
  - GET  /api/tickets/{id}
  - POST /api/tickets/{id}/reply {body, attachments[], internal?}
  - PUT  /api/tickets/{id}/assign {assignee_id}
  - PUT  /api/tickets/{id}/status {status}
- 事件：
  - TicketCreated, TicketAssigned, TicketSlaWarning, TicketSlaBreached, TicketResolved, TicketClosed, TicketReopened, TicketRepliedInternal, TicketRepliedExternal, RefundRequested

1. 表單與驗證
- 建立工單：subject 必填 5..120 字；description 需文字或附件其一；category 合法；priority 預設依分類或通路計算；聯絡方式需至少一種（電話/Email/LINE）。
- 回覆：外部回覆不可為空；附件類型與大小在允許清單；內部註記不可外發。
- 設定：SLA 分鐘數≥0；business_hours 為有效時段；模板需含語系與變數佔位檢查。

1. QA 驗收標準
- 工單生命週期完整：能建立、指派、回覆（內/外）、變更狀態、解決與關閉；逾時會告警。
- 與訂單/內用/預約資料可正確拉取並顯示 ingredients 與過敏快照。
- 巨集可批量套用動作與模板；模板變數正確替換；敏感資料依權限遮罩。
- 報表統計可對勾：列表彙總與明細相符；匯出檔欄位完整與一致。

1. 非功能性需求（NFR）
- 效能：
  - 清單查詢 P95 < 150ms（合理索引 + 快取）；回覆送出 < 1s；大附件使用簽名 URL 直傳。
- 可用性：
  - 快速鍵與巨集提升效率；手機亦可瀏覽與回覆關鍵工單。
- 可觀測性：
  - 所有關鍵操作記錄於 ticket_audits；SLA 告警與逾時事件可查詢。
- 安全：
  - 權限分層；PII 遮罩；附件病毒掃描（可外掛）；匯出具時效性與審計。

1. 風險與緩解
- 資料關聯不全導致誤判：統一以訂單/餐期/預約快照為真實來源；明確顯示缺漏資料標示。
- SLA 過嚴或過鬆：先以 MVP 指標落地，逐步調參；提供例外註記。
- 濫用模板導致不當回覆：模板審核與變更審計；關鍵情境強制二次確認。

1. 與其他規格的整合
- 客服處理規格（流程與政策）：docs/guides/customer/customer-service-spec.md
- 商城：docs/guides/mall-spec.md（訂單/出貨與客服橋接）
- 內用：docs/guides/dine-in/dine-in-spec.md（餐期、拆單、服務費與客服）
- 預約：docs/guides/reservations/reservation-spec.md（候補、押金與客服）
- 食材使用：docs/guides/ingredients-usage-spec.md（過敏/不吃避險與客服 SOP）
- 折扣券/活動：docs/guides/coupon/coupon-spec.md、docs/guides/discounts/discount-campaign-spec.md（核銷/讓利爭議處理）
- 財報：docs/guides/backstage/financial-reporting-spec.md（退款/補償對財務的影響）

1. 未來擴充
- 全通路整合（社群/聊天機器人）與雙向同步；智慧分流與建議回覆（LLM 輔助）。
- 品質稽核（QA）流程與抽樣評分；工單語意分類模型。
- 客訴與食品安全事件的專案化管理（CAPA 與批次追蹤）。
