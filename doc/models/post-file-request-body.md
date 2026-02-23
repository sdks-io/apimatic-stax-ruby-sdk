
# Post File Request Body

*This model accepts additional fields of type Object.*

## Structure

`PostFileRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `Binary` | Optional | - |
| `tag` | `String` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "file": "data:text/plain;name=string;base64,",
  "tag": "string",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

