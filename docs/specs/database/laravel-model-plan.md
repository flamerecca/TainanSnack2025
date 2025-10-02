# Laravel Model 設定規劃（依現有規格彙整）

本文件依據目前已完成之業務/技術規格（訂單、客服、折價券、折價活動、會員生日、財務、客人偏好與過敏等）彙整出 Eloquent Model
規劃與統一設定，作為後續開發的實作指引。適用 Laravel 12 與 PHP 8.4。

1. 目的

- 統一 Eloquent Model 設定（欄位型別、casts()、關聯、枚舉、審計、軟刪除），降低耦合與維護成本，確保跨模組資料一致與可測試性。

1. 範圍

- 涵蓋模型清單、命名與目錄結構、全域設定（時區/金額/JSON casts）、關聯與索引建議、審計與安全、Factory/Seeder 指南。
- 不含：第三方金流/物流/發票 SDK 實作細節。

1. 全域模型設定（建議）

- 時區：資料庫 datetime 欄位皆以 `datetime_tz` 儲存；App 時區預設 `Asia/Taipei`。
- 金額單位：以 NT$ 整數（元）儲存於 `unsignedInteger` 欄位（如 subtotal, discount_total, shipping_fee, tax_total,
  grand_total, amount）。
- Timestamps：預設 `$timestamps = true`，欄位為 created_at/updated_at；部分紀錄另有 domain 欄位（如
  paid_at、refunded_at、shipped_at）。
- 軟刪除：重要主檔建議啟用 `SoftDeletes`（如 Order, Ticket, Campaign, Coupon）；流水紀錄依需求評估（通常不啟用）。
- JSON：使用 casts() 將 JSON 欄位轉為陣列/集合（array/AsArrayObject/AsCollection）。
- 隱藏/補充：敏感欄位於 `$hidden` 隱藏（如 raw_payload）；衍生欄位於 `$appends` 視需要新增（例如 `number_formatted`）。

1. 命名與目錄結構

- 命名：使用單數 Model 名稱（Order、OrderItem、Payment...）。Pivot/記錄類採複合語意（CouponRedemption）。
- 目錄：放置於 `app/Models`。枚舉於 `app/Enums`。Policies 於 `app/Policies`。
- BaseModel：建立 `App\Models\BaseModel` 作為共用基底（後續實作），承載共用 casts 與 date format。現階段先定義規範：
    - 預設 `guarded = ['id']`；嚴謹路由與 FormRequest 控制可寫欄位。
    - `casts()`：共通 casts 如 `metadata => 'array'` 於子類複寫擴充。

1. 枚舉（Enums）

- 採 PHP 8.1+ Backed Enums；鍵名使用 TitleCase：
    - OrderStatus: Created, PendingPayment, Paid, Processing, Shipped, Delivered, Completed, Cancelled, Failed,
      Refunding, Refunded, Exception
    - PaymentStatus: Authorized, Captured, Failed, Voided
    - OrderPaymentStatus: Unpaid, Paid, Refunded, PartialRefunded
    - ShippingStatus: Unshipped, Shipped, Delivered
    - TicketStatus: New, Open, PendingCustomer, PendingInternal, Resolved, Closed
    - TicketPriority: Low, Normal, High, Urgent
    - CampaignType: FixedAmount, Percentage, FreeShipping, ThresholdAmount
    - BenefitType: FixedAmountCoupon, AutoDiscountFixed, FreeShipping, FreeGift


1. 典型 Model 程式碼範例（Laravel 12）

```php
<?php

namespace App\Models;

use App\Enums\OrderPaymentStatus;
use App\Enums\OrderStatus;
use App\Enums\ShippingStatus;
use Illuminate\Database\Eloquent\Casts\AsArrayObject;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\SoftDeletes;

class Order extends Model
{
    use HasFactory;
    use SoftDeletes;

    protected $guarded = ['id'];

    public function casts(): array
    {
        return [
            'subtotal' => 'int',
            'discount_total' => 'int',
            'shipping_fee' => 'int',
            'tax_total' => 'int',
            'grand_total' => 'int',
            'shipping_address' => AsArrayObject::class,
            'customer_preferences' => 'array',
            'applied_campaigns' => 'array',
            'metadata' => 'array',
            'status' => OrderStatus::class,
            'payment_status' => OrderPaymentStatus::class,
            'shipping_status' => ShippingStatus::class,
        ];
    }

    public function items(): HasMany
    {
        return $this->hasMany(OrderItem::class);
    }

    public function payments(): HasMany
    {
        return $this->hasMany(Payment::class);
    }

    public function refunds(): HasMany
    {
        return $this->hasMany(Refund::class);
    }

    public function shipments(): HasMany
    {
        return $this->hasMany(Shipment::class);
    }

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

1. 載入與效能建議

- 預設避免 N+1：在列表查詢預先 eager load 必要關聯（如 orders with ['items','payments']）。
- 侷限載入：Laravel 11+ 支援在 eager loading 上限制筆數或排序（`$query->latest()->limit(10)`）。
- 查詢索引：對高頻欄位建立索引（orders.status、orders.created_at、shipments.tracking_no）。
- 序列化：API 回傳使用 Eloquent API Resource；後台頁面使用分頁/篩選避免大列表一次載入。

1. 審計與安全

- 重要操作（退款、狀態變更、手動調整）寫入 `audit_logs`（另建 Model/表）。
- 授權：Policies 檢查 `orders.update/refund/export`、`support.*` 等；未授權動作不顯示。
- 速率限制：與控制器/Livewire 層搭配，避免濫用驗券/活動 API。

1. Factory 與 Seeder 指南

- 為每個主模型建立 Factory：OrderFactory 需同時產出 OrderItems；Payment/Refund 依機率關聯。
- 使用狀態工廠：`paid()`、`refunded()`、`shipped()` 等狀態快捷建立測資。
- 測試金額一律使用整數 NT$，避免浮點誤差。

1. 驗收標準（QA）

- 每個模型皆：
    - 具 casts() 並涵蓋金額/JSON/枚舉欄位。
    - 具主要關聯方法（HasMany/BelongsTo 等）且型別宣告正確。
    - 與文件欄位一致（名稱、資料型別、是否可為 null）。
- 列表查詢能在 P95 < 200ms（具索引且避免 N+1）。

1. 未來擴充

- 新增百分比折扣券、免運券模型。
- 發票/稅務模型細化（Invoice、Allowance）。
- 審計模型泛型化與事件訂閱（Observer）實作。
