
# Post Item Thumbnail Request Body

*This model accepts additional fields of type Object.*

## Structure

`PostItemThumbnailRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `Binary` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "file": "data:text/plain;name=string;base64,",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

