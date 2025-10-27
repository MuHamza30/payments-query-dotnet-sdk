
# Payments Partial Refund Request

## Structure

`PaymentsPartialRefundRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reference` | `string` | Required | - |
| `MValue` | [`MValue`](../../doc/models/m-value.md) | Required | - |

## Example (as JSON)

```json
{
  "reference": "reference8",
  "value": {
    "currency": "USD",
    "amount": 250
  }
}
```

