# MaytesApiClient::CheckoutPayment

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **uuid** | **String** | Use this to refund the payment |  |
| **type** | **String** | What the payment is. Several payments can share a type; always target a payment by &#x60;uuid&#x60;. |  |
| **status** | **String** |  |  |
| **amount** | **Integer** | What the payer was charged, in minor units |  |
| **service_fee_amount** | **Integer** | The part of &#x60;amount&#x60; that is the Maytes service fee; never refunded |  |
| **captured_amount** | **Integer** | Null while the payment is only authorised |  |
| **currency** | **String** |  |  |
| **captured_at** | **Time** |  |  |
| **refunded_amount** | **Integer** | Completed refunds of this payment |  |
| **refundable_amount** | **Integer** | The most a refund of this payment may take right now |  |
| **receipt_number** | **String** | The Maytes receipt number (&#x60;MYT-…&#x60;) the payer can quote, shown in the portal. Null until captured. |  |
| **provider_payment_intent_id** | **String** | The Stripe PaymentIntent id on your connected account |  |
| **provider_charge_id** | **String** | The Stripe charge id on your connected account |  |
| **payment_method** | [**CheckoutPaymentMethod**](CheckoutPaymentMethod.md) |  |  |
| **payer** | [**CheckoutPaymentPayer**](CheckoutPaymentPayer.md) | Who paid a &#x60;payment_request&#x60;. Null on the buyer&#39;s own payments. |  |
| **refunds** | [**Array&lt;CheckoutPaymentRefund&gt;**](CheckoutPaymentRefund.md) |  |  |

## Example

```ruby
require 'maytes_api_client'

instance = MaytesApiClient::CheckoutPayment.new(
  uuid: null,
  type: null,
  status: null,
  amount: null,
  service_fee_amount: null,
  captured_amount: null,
  currency: null,
  captured_at: null,
  refunded_amount: null,
  refundable_amount: null,
  receipt_number: null,
  provider_payment_intent_id: null,
  provider_charge_id: null,
  payment_method: null,
  payer: null,
  refunds: null
)
```

