# MaytesApiClient::CheckoutCreated

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **checkout_uuid** | **String** |  |  |
| **status** | **String** |  |  |
| **checkout_url** | **String** |  |  |
| **refund_url** | **String** | The Maytes refund screen for this checkout, for a popup in your own dashboard. Add &#x60;?refund&#x3D;full&#x60; or &#x60;?refund&#x3D;partial&#x60; to open on that step. Your staff sign in to the portal. |  |
| **expires_at** | **Time** |  |  |

## Example

```ruby
require 'maytes_api_client'

instance = MaytesApiClient::CheckoutCreated.new(
  checkout_uuid: null,
  status: null,
  checkout_url: null,
  refund_url: null,
  expires_at: null
)
```

