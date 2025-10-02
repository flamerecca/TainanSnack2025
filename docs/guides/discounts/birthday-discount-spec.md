# 顧客生日活動折扣規格（Birthday Discount Spec）

版本：v1.0
狀態：初版（MVP）
最後更新：2025-10-03

1. 目的（Purpose）
- 為顧客生日提供限定優惠（如免運、折扣碼、滿額折、贈品），提升會員黏著與回購。
- 與客戶資料（DOB/同意）、優惠券（coupon）與折扣活動（discount campaign）一致整合，確保一次性與防濫用。

1. 範圍（Scope）
- 涵蓋：生日資格判定、發放策略（自動/手動）、優惠型態、兌換規則、與 Mall/Dine-in 串接、後台（Filament）配置、事件與報表。
- 不含：通用會員點數與等級權益（另見 customer-spec 未來擴充）。

1. 名詞定義
- DOB：Date of Birth（生日日期），僅保存年月日；採使用者時區判定生日區間。
- 生日視窗（Birthday Window）：從生日當日 T0 起算的可用期間（例如 T0±7 天）。
- 一年一期（Per Cycle）：每自然年或每隔 365 天僅可領取與使用一次生日優惠。

1. 規則（MVP）
- 資格（Eligibility）：
  - 使用者需填寫 DOB 並同意生日行銷（birthday_marketing_opt_in=true）。
  - 需驗證電子郵件或電話至少一項；可設定需滿註冊 X 天後才可領取（避免即註冊即領取濫用）。
- 視窗（Window）：
  - 預設：生日當日含當日前後各 7 天（共 15 天）；可於後台調整。
  - 使用者時區為準，跨日以時區午夜為界。
- 優惠型態（擇一或組合）：
  - 固定金額折抵（NT$X）。
  - 百分比折扣（Y% off，上限 NT$Z）。
  - 免運費（限一般宅配/超取）。
  - 贈品（指定 SKU，庫存需檢查）。
- 疊加與優先級：
  - 與「折扣活動（discount campaigns）」默認不可疊加，除非活動明確標示可疊。
  - 與「優惠券（coupon）」不可重複使用兩張券；若生日優惠本身即是一張券則遵守 coupon 疊加規則。
  - 結帳計價順序依「折扣活動規格」：單品價 → 活動折扣 → 優惠券 → 運費/免運 → 稅。必要時生日優惠作為優惠券型態介接。
- 使用限制：
  - 每年限用一次（以 last_birthday_reward_at 記錄）；跨年重算。
  - 僅限本人帳號使用；不得轉讓。
  - 可限定最低消費、指定分類/商品可用；可排除特價品。
- 防濫用：
  - DOB 變更需冷卻期（例如 30 天）且僅允許每年調整一次。
  - 首次設定 DOB 後 24 小時內不得領取（可配置）。
  - 黑名單或異常帳號不發放。

1. 流程（Flow）
- 設定與驗證 DOB：
  - 會員中心填寫 DOB（年/月/日）與生日行銷同意；若曾設定，修改走審核/冷卻規則。
- 到期檢查與發放：
  - 後台批次/排程每日 00:05 以使用者時區批次選出「進入生日視窗且今年未發放」清單。
  - 發放策略：
    - 優惠券型：為每位符合條件者產生一張專屬一次性券碼（有效期 = 視窗結束日 23:59:59）。
    - 活動旗標型：於使用者帳號打上可用旗標，結帳時計算器套用生日規則。
  - 發送通知（Email/SMS/LINE）：包含有效期限、規則摘要與一鍵前往 CTA。
- 使用與核銷：
  - 使用者在視窗內結帳，系統驗證資格、期限、疊加規則與一次性；成功後標記 last_birthday_reward_at。
- 例外處理：
  - 客服可在後台人工重發（需記錄原因，並自動縮短效期或限制券型）。

1. 資料模型（建議，延伸 customer-spec）
- users（新增與沿用）：
  - birthday date nullable
  - timezone string nullable
  - birthday_verified_at datetime nullable（可不實作，保留）
  - birthday_marketing_opt_in boolean default false
  - last_birthday_reward_at datetime nullable
- coupons（參考 [coupon-spec.md](../coupon/coupon-spec.md)）：
  - 新增類型或標籤：type='birthday' 或 tags:["birthday"]，limit=1 per user per year。
- discount_campaigns（參考 discount-campaign-spec.md）：
  - 新增條件：requires_birthday=true, birthday_window_days_before/after。
- audit/logs：
  - 記錄 DOB 設定/修改、發放/核銷事件與操作人員。

1. 後台（Filament）
- 設定：
  - 生日視窗（前/後天數）、首設冷卻、變更冷卻、是否需驗證、可用渠道（Mall/Dine-in）。
  - 優惠型態模板（固定金額/百分比/免運/贈品）與上限、品類/商品包含/排除。
- 作業：
  - 今日應發清單、已發/已用情況、到期未用提醒。
  - 個人重發/撤銷；異常標記與黑名單。
- 報表：
  - 發放量、使用率、折抵金額、帶動營收、平均客單、與非生日對照組比較。

1. API 與事件（參考）
- API：
  - GET /api/me/birthday  → {date_of_birth, opt_in, eligible, window}
  - PUT /api/me/birthday  → {date_of_birth, opt_in}
  - POST /api/marketing/birthday/issue → 管理員手動發放（需要權限）
- 事件：
  - BirthdayWindowEntered, BirthdayRewardIssued, BirthdayRewardRedeemed, BirthdayRewardExpired

1. QA 驗收
- 能設定與更新 DOB（遵守冷卻與審核規則），並正確顯示生日視窗與可用性。
- 批次任務能於每日正確發放；過期自動失效；一年僅核銷一次。
- 疊加與優先級符合 coupon/discount-campaign 規範；跨時區判定正確。

1. 非功能性需求（NFR）
- 效能：
  - 每日批次在 5 分鐘內完成；查詢個人生日資格 P95 < 100ms。
- 可用性：
  - 通知模板多語系；行動端友好 CTA；即時顯示到期倒數。
- 安全與隱私：
  - DOB 為個資，僅最小化使用與遮罩顯示；遵守同意機制。

1. 與其他規格的整合
- 優惠券：見 guides/coupon/coupon-spec.md。
- 折扣活動：見 guides/discounts/discount-campaign-spec.md。
- 客戶：見 guides/customer-spec.md（新增 DOB 與生日同意）。
- 內用/預約：可選擇是否適用，若適用則於 dine-in 結帳同樣驗證視窗與一次性。
