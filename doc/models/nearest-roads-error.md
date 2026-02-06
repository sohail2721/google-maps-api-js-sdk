
# Nearest Roads Error

*This model accepts additional fields of type unknown.*

## Structure

`NearestRoadsError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `number` | Required | This is the same as the HTTP status of the response. |
| `message` | `string` | Required | A short description of the error. |
| `status` | `string` | Required | An error such as `INVALID_ARGUMENT`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "code": 229.44,
  "message": "message6",
  "status": "status2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

