
# Delete Item Bulk Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`DeleteItemBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ids` | `Array[UUID \| String]` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "ids": [
    "1d75b6bb-9353-4237-89b1-4a1e1a93b40a"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

