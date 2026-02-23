
# Post Terminal Signature Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PostTerminalSignatureRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `signature` | `String` | Optional | - |
| `transaction_id` | `UUID \| String` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "signature": "string",
  "transaction_id": "2b27b12d-62c9-4de8-837c-b2d3152f887b",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

