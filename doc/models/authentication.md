
# Authentication

Object that contains authentication related information.

## Structure

`Authentication`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Version` | `string` | Optional | The version of 3DS used to process the transaction.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10` |
| `Type` | `string` | Optional | - |
| `AuthenticationValue` | `string` | Optional | - |
| `Eci` | `string` | Optional | Electronic Commerce Indicator (ECI). Indicates the outcome of the 3DS authentication.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2` |
| `TransactionId` | `string` | Optional | A transaction identifier.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `64` |
| `CryptogramAlgorithm` | [`int?`](../../doc/models/number.md) | Optional | - |
| `ChallengePreference` | `string` | Optional | - |
| `AuthenticationFlow` | `string` | Optional | - |
| `NetworkScore` | `string` | Optional | - |
| `Brand` | `string` | Optional | - |

## Example (as JSON)

```json
{
  "version": "2.2.0",
  "type": "type2",
  "authenticationValue": "authenticationValue0",
  "eci": "eci8",
  "transactionId": "transactionId8"
}
```

