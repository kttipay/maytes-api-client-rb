# MaytesApiClient::CheckoutRefund

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **uuid** | **String** | The &#x60;refund_id&#x60; of the refund webhooks |  |
| **merchant_refund_ref** | **String** |  |  |
| **reason** | **String** |  |  |
| **status** | **String** | &#x60;processing&#x60; until Stripe confirms, then &#x60;completed&#x60;; &#x60;failed&#x60; when the money could not be returned |  |
| **amount** | **Integer** | Total across the payments refunded, in minor units |  |
| **currency** | **String** |  |  |
| **initiated_by** | [**CheckoutRefundInitiatedBy**](CheckoutRefundInitiatedBy.md) |  |  |
| **created_at** | **Time** |  |  |
| **completed_at** | **Time** |  |  |
| **payments** | [**Array&lt;CheckoutRefundPayment&gt;**](CheckoutRefundPayment.md) | One entry per payment this refund returns money from |  |

## Example

```ruby
require 'maytes_api_client'

instance = MaytesApiClient::CheckoutRefund.new(
  uuid: null,
  merchant_refund_ref: null,
  reason: null,
  status: null,
  amount: null,
  currency: null,
  initiated_by: null,
  created_at: null,
  completed_at: null,
  payments: null
)
```

