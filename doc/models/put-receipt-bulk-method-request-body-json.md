
# Put Receipt Bulk Method Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PutReceiptBulkMethodRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction_ids` | `Array[UUID \| String]` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "transaction_ids": [
    "c29dcf19-ff14-4e95-840e-aa9ff5c44854"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

