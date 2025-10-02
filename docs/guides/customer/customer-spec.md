# 客戶規格書（Customer Spec）

版本：v1.0
狀態：初版
最後更新：2025-10-03

1. 目的與願景
- 建立「客戶（Customer）」在台南小吃商城中的統一定義、資料結構與互動流程，支撐會員成長、精準行銷、下單體驗與售後服務。
- 與「食材字典（ingredients）」和「過敏/不吃偏好」深度整合，於商品瀏覽、推薦與結帳時提供風險避險與體驗優化。

1. 範圍（Scope）
- 涵蓋：客戶資料模型、註冊/登入、偏好（不吃/過敏）與行為事件、地址簿、等級與標籤、合規與隱私、與訂單/客服/行銷之整合、驗收與 NFR。
- 不含：第三方 SSO/身份供應商細節、複雜會員點數與聯名權益（另立文件）。

1. 名詞定義
- 客戶（Customer）：在商城內有瀏覽、加入購物車、下單、售後互動的個人。
- 偏好（Preferences）：顧客主動標記的「不吃」與「過敏」食材清單，參照 ingredients 字典。
- 等級（Tier）：依消費額或活動授予的會員等級，用於差異化行銷與服務。
- 標籤（Tags）：用於分眾的靜態或動態屬性（如「愛吃湯品」「避蝦」）。

1. 角色與權限（最小可行）
- 訪客：瀏覽、加入購物車、訪客結帳（需留聯絡與配送資訊）。
- 會員：上述功能 + 儲存偏好、地址簿、訂單查詢、售後申請。
- 後臺管理員：檢視與維護客戶基本資料、標籤、等級；不含查看完整卡號等敏感資料。

1. 資料模型（建議）
- users：
  - id, uuid
  - name, email unique nullable（支援電話註冊時 Email 可選）
  - phone unique nullable（E.164）
  - password（雜湊）
  - birthday date nullable（生日；僅用於生日活動與基礎分眾）
  - timezone string nullable（生日視窗與通知使用）
  - birthday_marketing_opt_in boolean default false（生日行銷同意）
  - birthday_verified_at datetime nullable（可選，若有驗證流程）
  - last_birthday_reward_at datetime nullable（上一期生日禮核銷時間）
  - tier enum{'basic','silver','gold','vip'} default 'basic'
  - tags json（字串陣列）
  - marketing_opt_in boolean default false（一般行銷同意）
  - metadata json nullable（來源、utm、推薦碼等）
  - created_at, updated_at, last_login_at nullable
- user_addresses：id, user_id, label（家/公司）, recipient_name, phone, country, city, district, address_line, zip, is_default boolean, created_at
- user_disliked_ingredients（pivot）：user_id, ingredient_id, created_at
- user_allergen_ingredients（pivot）：user_id, ingredient_id, severity enum{'low','medium','high'} nullable, created_at
- user_consents：id, user_id, type enum{'tos','privacy','marketing','birthday_marketing'}, version, consented_at, revoked_at nullable, metadata json

1. 關聯與整合
- ingredients：透過多對多關聯維護顧客「不吃/過敏」清單。參見 docs/specs/database/ingredients-database.md。
- orders：於下單寫入顧客當下偏好與商品 ingredients 快照於 order.metadata，用於出貨/客服比對。
- customer service：客服工單側邊欄顯示顧客偏好與過敏；詳見 docs/guides/customer-service-spec.md。
- mall：與整體流程與頁面定義一致；詳見 docs/guides/mall-spec.md。
- 生日活動：生日視窗、一次性核銷與發放規則；見 docs/guides/discounts/birthday-discount-spec.md。

1. 核心流程
7.1 註冊/登入
- 支援 Email/密碼、手機驗證碼（未來）；必須同意最新 TOS/Privacy。
- 首次登入引導設定「不吃/過敏」、常用地址，以及生日（date_of_birth）與生日行銷同意（可略過稍後再填）。
- DOB 一經設定，修改需遵守冷卻期與審核規則（詳見生日活動規格）。

7.2 偏好維護（不吃/過敏）
- 入口：會員中心與結帳頁。
- 互動：搜尋 ingredients，多選加入；過敏可選嚴重度；自由輸入將作為候選，後臺審核合併至字典。
- 風險：若移除關鍵過敏標記，於短期內下單仍顯示提醒一次。

7.3 商品瀏覽與推薦
- 於列表/詳情頁根據偏好標示「可能含」「過敏警示」；推薦算法排除嚴重過敏項、降低不吃項排序。

7.4 結帳避險
- 系統彙整購物車內 SKU 的 ingredients 與顧客偏好比對：
  - 過敏群組命中 → 顯示強提醒，需勾選「已知悉」才可繼續。
  - 不吃食材命中 → 顯示次要提醒，可繼續。
- 將提醒結果與「已知悉」記錄保存於 order.metadata。

7.5 售後與客服
- 客服查單時可一鍵將顧客新陳述的過敏/不吃加入其清單；並回寫改善建議至產品團隊。

1. 表單與驗證（建議）
- 基本資料：name（必填）、email 或 phone 至少一項、password（依 Fortify/Laravel 預設強度）。
- 偏好表單：ingredients 至少 0 項；過敏 severity 選填；自由輸入長度 <= 50。
- 地址：收件人、電話、行政區與郵遞區號校驗；預設地址唯一。

1. 隱私、合規與安全
- 儲存：只保存必要資料；敏感欄位（例如電話、地址、DOB）傳輸與靜態加密（至少資料庫加密或欄位加密策略）。
- 同意：一般行銷需 marketing_opt_in；生日行銷需 birthday_marketing_opt_in；皆於 user_consents 追蹤版本與撤回。
- 使用最小化：DOB 僅用於生日活動與基礎分眾，前台顯示採遮罩（僅顯示月/日）。
- 可攜與刪除：應提供資料匯出與刪除工作流（人工/自動）。
- 審計：登入與關鍵設定變更（偏好、地址、同意、DOB）需留痕與操作者。

1. 後臺管理（MVP）
- 檢索：依名稱、Email、電話、標籤、等級搜尋。
- 編輯：更新基礎資料、標籤、等級；查看偏好與歷史訂單、客服工單連結。
- 批次：匯入/匯出（CSV），僅限 Admin；隱藏敏感資料。

1. 報表與分眾
- 指標：新註冊數、啟用率（有下單/有設定偏好）、回購率、LTV、過敏提示觸發率。
- 分眾：依等級、標籤、近 30 天品類偏好（粥/米食/湯品）、過敏群組建立行銷名單。

1. API 與事件（參考設計）
- API（示例）：
  - GET /api/me
  - PUT /api/me/profile
  - GET /api/me/preferences, PUT /api/me/preferences
  - GET /api/me/addresses, POST/PUT/DELETE /api/me/addresses/{id}
  - GET /api/me/birthday  → {date_of_birth, timezone, birthday_marketing_opt_in, eligible, window}
  - PUT /api/me/birthday  → {date_of_birth, timezone, birthday_marketing_opt_in}
- 事件：
  - UserRegistered, UserLoggedIn, UserUpdatedPreferences, UserPlacedOrder, BirthdayRewardIssued
  - 事件負載含關鍵欄位，供數據管道與推薦系統使用；生日事件另包含 window 與 reward_id（如為券）。

1. 驗收標準（QA）
- 註冊/登入：能正常建立與登入，需同意 TOS/Privacy 才可完成註冊。
- 偏好：可搜尋/新增/移除不吃與過敏；結帳強/弱提醒邏輯正確並記錄於訂單。
- 地址：新增/編輯/刪除/設為預設皆正確；結帳可帶入預設地址。
- 生日：可設定/更新 DOB 與生日行銷同意；符合生日視窗時能正確顯示「可用」，一年僅核銷一次。
- 後臺：可依關鍵條件搜尋；能調整等級與標籤；查看偏好、生日欄位與訂單列表。

1. 非功能性需求（NFR）
- 效能：
  - 偏好查詢 P95 < 120ms（快取熱門 ingredients）；
  - 顧客檔案載入 P95 < 200ms。
- 可用性：
  - 行動優先、可及時儲存；表單錯誤即時提示；
  - 偏好選擇支援模糊搜尋與常見快速選。
- 可觀測性：
  - 登入/註冊/偏好更新/結帳提示觸發事件化；
  - 追蹤轉換漏斗與過敏避險成效。
- 安全：
  - 密碼雜湊、登入限制與 2FA（未來）；
  - 個資遮罩顯示，最小權限原則。

1. 風險與緩解
- 食材同義詞導致偏好設置不齊 → 以 aliases 與審核流程清理。
- 使用者遺忘更新過敏清單 → 定期提醒卡與結帳再次提醒。
- 行銷過度打擾 → 嚴格尊重 marketing_opt_in 與退訂機制。

1. 未來擴充
- 會員點數、生日禮擴充（等級化/多檔期/多型態）、專屬折扣與任務化成就。
- 多語系個資欄位與地址格式；跨境配送支援。
- 偏好學習：依瀏覽/下單自動推測「喜好口味」標籤，人工可調整。
