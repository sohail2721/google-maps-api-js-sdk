
# Nearest Roads Error Response Error

*This model accepts additional fields of type unknown.*

## Structure

`NearestRoadsErrorResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | [`NearestRoadsError \| undefined`](../../doc/models/nearest-roads-error.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "error": {
    "code": 238.32,
    "message": "message4",
    "status": "status6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

