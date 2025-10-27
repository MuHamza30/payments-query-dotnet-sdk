
# Card 3

An object that contains information about the card used.

## Structure

`Card3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Number` | [`Number3`](../../doc/models/number-3.md) | Optional | An object that contains information about the card number. |
| `Brand` | `object` | Optional | An object that contains information about the brand. The brand values can be Visa, Mastercard etc. |

## Example (as JSON)

```json
{
  "number": {
    "last4Digits": "last4Digits2"
  },
  "brand": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

