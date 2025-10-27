
# Transaction History

Object containing details of the last transaction.

## Structure

`TransactionHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AttemptsLastDay` | [`int?`](../../doc/models/number.md) | Optional | Number of transactions (successful or abandoned) for this cardholder account within the last 24 hours. |
| `AttemptsLastYear` | [`int?`](../../doc/models/number.md) | Optional | Number of transactions (successful or abandoned) for this cardholder account within the last year. |
| `CompletedLastSixMonths` | [`int?`](../../doc/models/number.md) | Optional | Number of purchases with this customer account during the previous six months. |
| `AddCardsLastDay` | [`int?`](../../doc/models/number.md) | Optional | Number of attempts to add a card in the last 24hrs. |
| `ShippingAddressFirstUsedAt` | `string` | Optional | When the shipping address used for the transaction was first used. |

## Example (as JSON)

```json
{
  "attemptsLastDay": 178,
  "attemptsLastYear": 180,
  "completedLastSixMonths": 56,
  "addCardsLastDay": 96,
  "shippingAddressFirstUsedAt": "shippingAddressFirstUsedAt4"
}
```

