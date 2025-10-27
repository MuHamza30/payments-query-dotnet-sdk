
# Payment Refused Response

## Structure

`PaymentRefusedResponse`

## Inherits From

[`DeviceDataResponse201`](../../doc/models/device-data-response-201.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RefusalDescription` | `string` | Optional | Additional context on the refusal. |
| `RefusalCode` | `string` | Optional | Response code for the request. |
| `Advice` | [`Advice`](../../doc/models/advice.md) | Optional | Contains suggested next actions for this request. |
| `PaymentInstrument` | [`PaymentsResponsePaymentInstrument`](../../doc/models/payments-response-payment-instrument.md) | Optional | - |
| `UpdatedPaymentInstrument` | [`UpdatedPaymentInstrument`](../../doc/models/updated-payment-instrument.md) | Optional | Details of the updated payment instrument. |
| `RiskFactors` | [`List<RiskFactor>`](../../doc/models/risk-factor.md) | Optional | Any risk factors which have been identified for the authorization. This section will not appear if no risks are identified. |
| `Fraud` | [`Fraud`](../../doc/models/fraud.md) | Optional | Details of the outcome of the Fraud assessment |
| `ThreeDS` | [`Verification`](../../doc/models/verification.md) | Optional | Details of the outcome of the 3DS authentication |
| `Exemption` | [`PaymentsExemption`](../../doc/models/payments-exemption.md) | Optional | An object containing information about the exemption. |
| `Token` | [`Token`](../../doc/models/token.md) | Optional | Details of the token created |

## Example (as JSON)

```json
{
  "outcome": "refused",
  "transactionReference": "transactionReference8",
  "refusalDescription": "refusalDescription4",
  "refusalCode": "refusalCode0",
  "advice": {
    "code": "code8"
  },
  "paymentInstrument": {
    "type": "type0",
    "cardBin": "cardBin6",
    "lastFour": "lastFour4",
    "countryCode": "countryCode4",
    "expiryDate": {
      "year": 20,
      "month": 244
    }
  },
  "updatedPaymentInstrument": {
    "appliedNetworkToken": false,
    "type": "card/plain",
    "accountUpdaterMessage": "The merchant is not registered in the update program",
    "cardNumber": "cardNumber2",
    "cardBin": "cardBin2"
  }
}
```

