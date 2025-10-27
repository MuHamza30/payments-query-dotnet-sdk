
# Links

Self link and next action links.

## Structure

`Links`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Self` | [`Self1`](../../doc/models/self-1.md) | Required | Self link to the page. |
| `PaymentsCancel` | [`PaymentsCancel`](../../doc/models/payments-cancel.md) | Optional | Next action links. |
| `PaymentsEvents` | [`PaymentsEvents`](../../doc/models/payments-events.md) | Optional | Next action links. |
| `PaymentsSettle` | [`PaymentsSettle`](../../doc/models/payments-settle.md) | Optional | Next action links. |
| `PaymentsPartialSettle` | [`PaymentsPartialSettle`](../../doc/models/payments-partial-settle.md) | Optional | Next action links. |

## Example (as JSON)

```json
{
  "self": {
    "href": "href0"
  },
  "payments:cancel": {
    "href": "href6"
  },
  "payments:events": {
    "href": "href4"
  },
  "payments:settle": {
    "href": "href6"
  },
  "payments:partialSettle": {
    "href": "href0"
  }
}
```

