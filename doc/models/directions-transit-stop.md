
# Directions Transit Stop

*This model accepts additional fields of type unknown.*

## Structure

`DirectionsTransitStop`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | [`LatLngLiteral`](../../doc/models/lat-lng-literal.md) | Required | An object describing a specific location with Latitude and Longitude in decimal degrees. |
| `name` | `string` | Required | The name of the transit stop. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "location": {
    "lat": 205.22,
    "lng": 218.24,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "name": "name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

