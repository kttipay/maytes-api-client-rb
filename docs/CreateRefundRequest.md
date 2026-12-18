# MaytesApiClient::CreateRefundRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **reason** | **String** | Free-text reason; forwarded to Stripe as refund metadata. | [optional] |
| **merchant_refund_ref** | **String** | Your own tag for this refund, sent back in the refund webhooks. Not an idempotency key. |  |

## Example

```ruby
require 'maytes_api_client'

instance = MaytesApiClient::CreateRefundRequest.new(
  reason: null,
  merchant_refund_ref: null
)
```

