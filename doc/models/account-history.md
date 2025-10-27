
# Account History

Customer account history.

## Structure

`AccountHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CreatedAt` | `string` | Optional | Date the customer account was created. |
| `ModifiedAt` | `string` | Optional | Date the customer account was last modified. |
| `PasswordModifiedAt` | `string` | Optional | Date the password for the customer account was last modified. |
| `PaymentAccountEnrolledAt` | `string` | Optional | Date the payment account was added to the cardholder account. |

## Example (as JSON)

```json
{
  "createdAt": "createdAt2",
  "modifiedAt": "modifiedAt2",
  "passwordModifiedAt": "passwordModifiedAt0",
  "paymentAccountEnrolledAt": "paymentAccountEnrolledAt2"
}
```

