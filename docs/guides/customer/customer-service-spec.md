# 客服處理規格書（Customer Service Spec）

版本：v1.0  
狀態：初版  
最後更新：2025-10-03

1. 目的與願景
- 以「快速、準確、可追溯」為目標，建立台南小吃商城的客服處理標準，降低售後成本並提升顧客滿意與回購。
- 與商品、訂單、食材過敏字典緊密整合，將風險前置、資訊透明化，形成閉環改善。

1. 範圍（Scope）
- 涵蓋：多渠道工單整合（Email/電話/LINE/站內訊息）、分類與優先級、SLA/排班與升級、常見情境 SOP、退款/退貨/補寄、品質與溫層異常、過敏爭議、溝通模板與宏、報表與指標、稽核與追蹤。
- 不含：金流供應商對接細節、第三方客服系統選型（另立文件）。

1. 名詞定義
- 工單（Ticket）：一則需要處理的客訴/詢問，具唯一編號與狀態生命週期。
- 對話（Conversation）：工單內的訊息串（客服與顧客、內部備註）。
- 宏（Macro）：可重用的回覆模板與操作集合（加標籤、變更狀態等）。
- SLA（Service Level Agreement）：承諾之首次回覆/解決時限。
- RMA（Return Merchandise Authorization）：退貨授權編號與流程。

1. 角色與權限（MVP）
- 客服專員（Agent）：讀寫工單、使用宏、申請退款/補寄、加註備註。
- 客服組長（Lead）：調整分類與優先級、手動升級、核准超額補償、績效檢視。
- 後臺管理員（Admin）：配置字典（分類/標籤/宏）、SLA 參數、報表匯出、審計。

1. 資料模型（高階）
- tickets：id, code, user_id nullable, order_id nullable, channel enum{'email','phone','line','inbox'}, category, priority enum{'low','normal','high','urgent'}, status enum{'new','open','pending','on_hold','waiting_customer','escalated','resolved','closed'}, sla_policy_id nullable, assignee_id nullable, tags json, metadata json, created_at, updated_at, closed_at nullable
- ticket_messages：id, ticket_id, sender_type enum{'user','agent','system'}, sender_id nullable, body text, attachments json, internal boolean, created_at
- ticket_actions（審計）：id, ticket_id, actor_id, action enum{'status_change','category_change','merge','split','refund','reship','note','escalate'}, from json nullable, to json nullable, created_at
- attachments：id, ticket_id, path, type, size, created_at
- sla_policies：id, name, first_response_minutes, full_resolution_minutes, business_hours json, apply_when json（規則）
- macros：id, name, actions json（如：add_tag/remove_tag/update_status/append_message/assign/issue_refund_template）
- 字典與整合：ingredients 與 user_allergen_ingredients（參見 docs/specs/database/ingredients-database.md）、orders 與 shipments 快照（mall-spec 規範）。

1. 渠道與進單（Inbound）
- Email：support@domain；以主旨與寄件人自動建立/合併工單。
- 電話：客服紀錄摘要與關鍵時間（來電時間、時長），必要時上傳錄音檔。
- LINE/站內訊息：串接 webhook，自動附帶 user_id 與最近訂單。
- 自動關聯：若訊息含訂單編號/電話/Email，嘗試關聯 order_id 與 user_id。

1. 工單分類與優先級
- 大類（category）：配送/物流、商品品質、訂單異動、付款與發票、過敏與成份、行銷活動、其他。
- 推薦標籤（tags）：冷藏/冷凍、溫層異常、延誤、缺漏、破損、過敏、口味、加熱方式。
- 優先級規則（範例）：
  - urgent：過敏反應與食品安全、配送當日需要處置的延誤/溫層異常。
  - high：缺漏/破損、出貨錯誤需即時補救。
  - normal：一般諮詢、加熱方式、發票索取。
  - low：行銷資訊、建議回饋。

1. SLA 與排班
- 業務時間：週一至週日 09:00–21:00（旺季可延長）。
- 首次回覆：urgent 15 分鐘、high 60 分鐘、normal 8 小時、low 24 小時。
- 完整解決：urgent 4 小時、high 24 小時、normal 3 天、low 5 天。
- 逾時提醒：T-5 分鐘與逾期即時通知；自動升級到組長。
- 排班：每日早/晚班；交班需清零待回覆列隊並交接重點工單。

1. 工單生命週期（狀態機）
- new → open（接案） → pending（等待內部處理/倉儲/物流） → waiting_customer（等待顧客回覆） → resolved（提供解法/補償完成） → closed（超過 N 日未回覆自動關閉）。
- 任意狀態可 on_hold（外部依賴暫停）或 escalated（升級處理）。
- 自動化：
  - 關聯訂單含過敏強提醒紀錄時，自動添加 tag: 'allergen-warning-shown'。
  - 提及關鍵詞「過敏」「起疹」「腹瀉」→ 提升為 urgent 並顯示安全 SOP。

1. 常見情境 SOP（重點）
10.1 配送延誤/未達時段
- 查物流節點與溫層：若超時或溫層異常，提供補寄或退款二選一；高價/易腐預設補寄。
- 溝通模板：致歉 + 預計改約時段 + 補償（折扣碼或加料）。

10.2 缺漏/錯品/破損
- 請顧客拍照上傳；比對出貨單與配貨照片（若有）。
- 補救：當日可補寄則補寄；否則退款該品項金額 + 運費調整。紀錄 ticket_actions='reship' 或 'refund'。

10.3 過敏/不吃爭議
- 檢視 ingredients 與商品配方快照；比對顧客偏好/過敏清單是否已有強提醒並勾選知悉。
- 若系統未正確提醒：優先退款且補償折扣碼；建立缺陷追蹤並標註 root_cause。
- 若已提醒且顧客仍下單：視情節提供部分補償；更新推薦與前端提示文案以降低誤解。

10.4 溫層/鮮度異常（冷藏/冷凍）
- 依簽收時間與到貨溫層紀錄判定；必要時調查物流供應商。
- 優先補寄；再犯則改物流路線或包材，記錄風險事件。

10.5 加熱方式/口味不符諮詢
- 提供產品加熱指引、影片/圖文連結（商品頁段落）。
- 蒐集口味反饋，標籤 taste-feedback，週會彙整至產品團隊。

10.6 退款/退貨/RMA
- 可退條件：未開封、品質異常、配送錯誤；易腐品多採「毋須退回」。
- 退款路徑：信用卡原路退；貨到付款以轉帳/折抵碼。
- 權限：超 NT$300 補償需組長核准，超 NT$1,000 需 Admin。

1. 宏與模板（Macros/Templates）
- 類別：
  - 配送延誤致歉 + 改約 + 折扣碼
  - 缺漏補寄通知（附品項）
  - 溫層異常處置告知
  - 過敏風險提醒與知悉確認
  - 退款完成通知（含工作日）
- 宏動作示例：add_tag('delay'), update_status('pending'), append_message(template_id), assign(queue='logistics'), set_priority('high')。

1. 與資料字典/訂單整合
- 食材字典：於工單側邊欄顯示商品 ingredients 與過敏群組；可一鍵新增顧客不吃/過敏。
- 訂單快照：顯示下單時 ingredients/過敏提醒是否觸發與顧客「已知悉」記錄。
- 出貨單/廚房單：供客服比對補寄內容，避免二次錯誤。
- 參考：docs/specs/database/ingredients-database.md、docs/guides/mall-spec.md。

1. 報表與關鍵指標（KPIs）
- SLA：首次回覆符合率/逾期率；完整解決時間中位數與 P90。
- 量級：工單量（日/週/月）、類別分佈、渠道占比。
- 品質：重開率、轉接/升級率、CSAT（滿意度）、NPS（可選）。
- 風險：溫層異常率、過敏爭議率、缺漏率、物流商比較。

1. 驗收標準（QA）
- 工單：可建立/分配/回覆/加註，狀態流符合規範；附件可上傳與預覽。
- SLA：逾時提醒與升級自動化生效；報表可正確統計。
- 整合：工單能正確關聯訂單與顧客偏好/過敏；宏可一鍵套用動作。
- 退款/補寄：動作寫入 ticket_actions，金額/單號留痕可稽核。

1. 非功能性需求（NFR）
- 效能：工單列表 P95 < 200ms；搜尋與篩選 P95 < 250ms。
- 可用性：快捷鍵與宏面板；行動端回覆體驗優化；內外部訊息分層清晰。
- 可觀測性：事件化紀錄（狀態改變、升級、退款、補寄）；審計日誌保存 3 年。
- 安全：遮罩個資（電話/地址）；附件病毒掃描；權限分級。

1. 風險與緩解
- 口語與方言造成分類困難 → 關鍵詞字典與人工校正流程；建立 aliases。
- 忙線高峰造成逾時 → 排班與彈性人力；宏與自動化減少處理時間。
- 供應鏈/物流不穩 → 設定地區/時段限制；異常自動通知與事後復盤。

1. 未來擴充
- 與聊天機器人/LLM 智能回覆整合（先由人工審核）；知識庫自助服務。
- 價值預測與保留模型：針對高價值用戶給予更快 SLA 與專員。
- 全通路整合（門市 POS 退換/查單）。
