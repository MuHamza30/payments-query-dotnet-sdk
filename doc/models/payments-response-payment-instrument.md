
# Payments Response Payment Instrument

## Structure

`PaymentsResponsePaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | - |
| `CardBin` | `string` | Optional | - |
| `LastFour` | `string` | Optional | - |
| `CountryCode` | `string` | Optional | - |
| `ExpiryDate` | [`ExpiryDate`](../../doc/models/expiry-date.md) | Optional | Contains your customer's card or token expiry date. |
| `CardBrand` | `string` | Optional | - |
| `FundingType` | `string` | Optional | - |
| `Category` | `string` | Optional | - |
| `IssuerName` | `string` | Optional | - |
| `PaymentAccountReference` | `string` | Optional | - |

## Example (as JSON)

```json
{
  "type": "type6",
  "cardBin": "cardBin0",
  "lastFour": "lastFour0",
  "countryCode": "countryCode0",
  "expiryDate": {
    "year": 20,
    "month": 244
  }
}
```

