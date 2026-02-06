
# Directions Transit Agency

*This model accepts additional fields of type unknown.*

## Structure

`DirectionsTransitAgency`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | The name of this transit agency. |
| `phone` | `string \| undefined` | Optional | The transit agency's phone number. |
| `url` | `string \| undefined` | Optional | The transit agency's URL. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "phone": "phone4",
  "url": "url8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

