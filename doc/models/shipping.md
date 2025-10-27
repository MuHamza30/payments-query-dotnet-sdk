
# Shipping

## Structure

`Shipping`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Method` | [`MethodEnum?`](../../doc/models/method-enum.md) | Optional | The shipping method used. |
| `TimeFrame` | [`TimeFrameEnum?`](../../doc/models/time-frame-enum.md) | Optional | - |
| `Email` | `string` | Optional | The email address used for an electronic delivery.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `128`, *Pattern*: `^.+@.+$` |
| `Phone` | `string` | Optional | The phone number used for delivery.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `20`, *Pattern*: `^[0-9]*$` |
| `FirstName` | `string` | Optional | First name used on the shipping address.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `22` |
| `LastName` | `string` | Optional | Last name used on the shipping address.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `22` |
| `Address` | [`PaymentsShippingAddress`](../../doc/models/payments-shipping-address.md) | Optional | - |

## Example (as JSON)

```json
{
  "method": "store",
  "timeFrame": "electronic",
  "email": "email4",
  "phone": "phone2",
  "firstName": "firstName2"
}
```

