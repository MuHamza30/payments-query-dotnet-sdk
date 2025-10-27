
# Payments Sub Merchant

Your sub-merchant's details.

## Structure

`PaymentsSubMerchant`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | The name of your subMerchant's company.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `25`, *Pattern*: `^(?!\s*$)[A-Za-z0-9 ]*$` |
| `Reference` | `string` | Required | Unique merchant reference.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `15`, *Pattern*: `[0-9]*$` |
| `Address` | [`PaymentsSubMerchantAddress`](../../doc/models/payments-sub-merchant-address.md) | Required | Contains the subMerchant address information. |
| `PhoneNumber` | `string` | Optional | Phone number of your subMerchant's company.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `20`, *Pattern*: `^(?!\s*$)[0-9\s()+\-/.x]*$` |
| `TaxReference` | `string` | Optional | Tax Reference of your subMerchant's company.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `20`, *Pattern*: `^(?!\s*$)[a-zA-Z0-9\s-]*$` |
| `Email` | `string` | Optional | Email address of your subMerchant's company.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `40`, *Pattern*: `^.+@.+$` |

## Example (as JSON)

```json
{
  "name": "Merchant Plc",
  "reference": "123456789012345",
  "address": {
    "postalCode": "SW1 1AA",
    "street": "221B Baker Street",
    "city": "London",
    "state": "GB",
    "countryCode": "GB"
  },
  "phoneNumber": "987-65-4321",
  "taxReference": "987-65-4321",
  "email": "email@example.com"
}
```

