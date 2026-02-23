
# Post Credit Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PostCreditRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_method_id` | `UUID \| String` | Optional | - |
| `total` | `Float` | Optional | - |
| `meta` | `Object` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "payment_method_id": "c00a2852-cac9-48b2-ac7f-7a22243caae6",
  "total": 50.0,
  "meta": {},
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

