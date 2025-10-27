
# Token

Details of the token created

## Structure

`Token`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional | - |
| `TokenId` | `string` | Optional | - |
| `TokenExpiryDateTime` | `string` | Optional | - |
| `CardNumber` | `string` | Optional | - |
| `CardHolderName` | `string` | Optional | - |
| `CardExpiry` | [`ExpiryDate`](../../doc/models/expiry-date.md) | Optional | Contains your customer's card or token expiry date. |
| `Bin` | `string` | Optional | - |
| `FundingType` | `string` | Optional | - |
| `CountryCode` | `string` | Optional | - |
| `SchemeReference` | `string` | Optional | - |
| `Conflicts` | [`TokenResponseConflicts`](../../doc/models/token-response-conflicts.md) | Optional | - |

## Example (as JSON)

```json
{
  "href": "https://try.access.worldpay.com/tokens/eyJrIjoxLCJkIjoiUW5rZHBXZDZ1MzBBY0I0MTVJQUdPeGE3ZkFobE1lTjJyYk05eDZxQUJ2RT0ifQ",
  "tokenId": "9997095516055002467",
  "tokenExpiryDateTime": "04/12/2024 11:49:56",
  "cardNumber": "4000********1091",
  "cardHolderName": "Sherlock Holmes",
  "bin": "400000",
  "fundingType": "debit",
  "schemeReference": "060720116005060"
}
```

