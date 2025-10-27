
# Settle Response

## Structure

`SettleResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Outcome` | [`OutcomeEnum?`](../../doc/models/outcome-enum.md) | Optional | - |
| `Links` | [`PaymentsLink`](../../doc/models/payments-link.md) | Optional | Return details about the status of the payment |
| `Actions` | [`SettleActionList`](../../doc/models/settle-action-list.md) | Optional | - |

## Example (as JSON)

```json
{
  "outcome": "sentForSettlement",
  "_links": {
    "self": {
      "href": "href0"
    }
  },
  "_actions": {
    "refundPayment": {
      "href": "href6",
      "method": "method2"
    },
    "partiallyRefundPayment": {
      "href": "href6",
      "method": "method2"
    }
  }
}
```

