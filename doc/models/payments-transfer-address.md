
# Payments Transfer Address

Sender's address.

## Structure

`PaymentsTransferAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address1` | `string` | Optional | Must be supplied if `city` is provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80`, *Pattern*: `^(?!\s*$)[a-zA-Z0-9\s]*$` |
| `Address2` | `string` | Optional | **Constraints**: *Minimum Length*: `1`, *Maximum Length*: `80`, *Pattern*: `^(?!\s*$)[a-zA-Z0-9\s]*$` |
| `City` | `string` | Optional | Must be supplied if `address1` is provided.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `50`, *Pattern*: `^(?!\s*$)[a-zA-Z0-9\s]*$` |
| `PostalCode` | `string` | Optional | **Constraints**: *Minimum Length*: `1`, *Maximum Length*: `10`, *Pattern*: `^(?!\s*$)[a-zA-Z0-9\s]*$` |
| `State` | `string` | Optional | 1-3 alphanumeric characters and spaces.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `3`, *Pattern*: `^(?!\s*$)[a-zA-Z0-9\s]*$` |
| `CountryCode` | `string` | Required | Country code in [ISO 3166-1 Alpha-2 format](/products/reference/supported-countries-currencies#iso-country-codes). |

## Example (as JSON)

```json
{
  "address1": "address18",
  "address2": "address22",
  "city": "city0",
  "postalCode": "postalCode2",
  "state": "state6",
  "countryCode": "countryCode4"
}
```

