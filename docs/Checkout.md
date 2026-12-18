# MaytesApiClient::Checkout

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **checkout_uuid** | **String** |  |  |
| **merchant_order_id** | **String** |  |  |
| **status** | **String** |  |  |
| **transaction_ref** | **String** | Always null. Will be removed in a future API version. |  |
| **checkout_url** | **String** |  |  |
| **refund_url** | **String** | The Maytes refund screen for this checkout, for a popup in your own dashboard. Add &#x60;?refund&#x3D;full&#x60; or &#x60;?refund&#x3D;partial&#x60; to open on that step. Your staff sign in to the portal. |  |
| **merchant_expires_at** | **Time** |  |  |
| **captured_at** | **Time** |  |  |
| **return_url** | **String** |  |  |
| **cancel_url** | **String** |  |  |
| **amount** | **Integer** |  |  |
| **currency** | **String** |  |  |
| **site** | [**CheckoutSite**](CheckoutSite.md) | The site this checkout is for, or null when it names none. |  |
| **service_fee** | [**Fee**](Fee.md) |  |  |
| **refunded_amount** | **Integer** |  |  |
| **remaining_amount** | **Integer** |  |  |
| **merchant_processor_fee** | **Integer** |  |  |
| **merchant_service_fee** | **Integer** |  |  |
| **last_refund_at** | **Time** |  |  |

## Example

```ruby
require 'maytes_api_client'

instance = MaytesApiClient::Checkout.new(
  checkout_uuid: null,
  merchant_order_id: null,
  status: null,
  transaction_ref: null,
  checkout_url: null,
  refund_url: null,
  merchant_expires_at: null,
  captured_at: null,
  return_url: null,
  cancel_url: null,
  amount: null,
  currency: null,
  site: null,
  service_fee: null,
  refunded_amount: null,
  remaining_amount: null,
  merchant_processor_fee: null,
  merchant_service_fee: null,
  last_refund_at: null
)
```

