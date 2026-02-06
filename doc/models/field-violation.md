
# Field Violation

*This model accepts additional fields of type unknown.*

## Structure

`FieldViolation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `string` | Required | The name of the invalid field. |
| `description` | `string` | Required | A short description of the error. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "field": "field8",
  "description": "description4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

