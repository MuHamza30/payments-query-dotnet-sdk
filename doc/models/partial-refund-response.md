
# Partial Refund Response

## Structure

`PartialRefundResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Outcome` | [`OutcomeEnum?`](../../doc/models/outcome-enum.md) | Optional | - |
| `Links` | [`PaymentsLink`](../../doc/models/payments-link.md) | Optional | Return details about the status of the payment |
| `Actions` | [`PartialRefundActionList`](../../doc/models/partial-refund-action-list.md) | Optional | - |

## Example (as JSON)

```json
{
  "outcome": "authorized",
  "_links": {
    "self": {
      "href": "href0"
    }
  },
  "_actions": {
    "partiallyRefundPayment": {
      "href": "href6",
      "method": "method2"
    }
  }
}
```

