# MaytesApiClient::CheckoutRefundPayment

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_uuid** | **String** | The payment refunded, as listed by the payments endpoint |  |
| **amount** | **Integer** |  |  |
| **method** | **String** | &#x60;hold_reduction&#x60;: taken out of an authorised additional before its capture, with no refund at Stripe |  |
| **status** | **String** | &#x60;processing&#x60; until Stripe confirms, then &#x60;completed&#x60;; &#x60;failed&#x60; when the money could not be returned |  |
| **failure_reason** | **String** |  |  |
| **provider_refund_id** | **String** | The Stripe refund id (&#x60;re_…&#x60;) on your connected account |  |

## Example

```ruby
require 'maytes_api_client'

instance = MaytesApiClient::CheckoutRefundPayment.new(
  payment_uuid: null,
  amount: null,
  method: null,
  status: null,
  failure_reason: null,
  provider_refund_id: null
)
```

