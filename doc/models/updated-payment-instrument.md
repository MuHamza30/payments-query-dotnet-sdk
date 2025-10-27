
# Updated Payment Instrument

Details of the updated payment instrument.

## Structure

`UpdatedPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AppliedNetworkToken` | `bool?` | Optional | Returned if the payment instrument was swapped for a network token. |
| `Type` | [`TypeEnum?`](../../doc/models/type-enum.md) | Optional | - |
| `AccountUpdaterMessage` | [`AccountUpdaterMessageEnum?`](../../doc/models/account-updater-message-enum.md) | Optional | Details on the type of payment instrument update. |
| `CardNumber` | `string` | Optional | - |
| `CardBin` | `string` | Optional | The updated card BIN (Bank Identification Number). |
| `LastFour` | `string` | Optional | The four digits of the updated card. Some characters may be obfuscated with a * if the PAN length is less than 16 characters. |
| `ExpiryDate` | [`ExpiryDate`](../../doc/models/expiry-date.md) | Optional | Contains your customer's card or token expiry date. |
| `CardBrand` | `string` | Optional | The brand of the updated card. In rare circumstances a card may be reissued under a different brand. |
| `FundingType` | `string` | Optional | How the card is funded. |
| `CountryCode` | `string` | Optional | - |

## Example (as JSON)

```json
{
  "type": "card/plain+masked",
  "accountUpdaterMessage": "The account number was changed",
  "cardBin": "444433",
  "lastFour": "1111",
  "appliedNetworkToken": false,
  "cardNumber": "cardNumber0"
}
```

