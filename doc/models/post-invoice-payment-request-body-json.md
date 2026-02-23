
# Post Invoice Payment Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PostInvoicePaymentRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_method_id` | `UUID \| String` | Optional | - |
| `apply_balance` | `TrueClass \| FalseClass` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "payment_method_id": "00aa237f-4511-4727-b657-6f13f8497a82",
  "apply_balance": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

