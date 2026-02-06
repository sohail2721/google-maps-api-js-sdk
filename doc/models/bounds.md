
# Bounds

A rectangle in geographical coordinates from points at the southwest and northeast corners.

*This model accepts additional fields of type unknown.*

## Structure

`Bounds`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `northeast` | [`LatLngLiteral`](../../doc/models/lat-lng-literal.md) | Required | An object describing a specific location with Latitude and Longitude in decimal degrees. |
| `southwest` | [`LatLngLiteral`](../../doc/models/lat-lng-literal.md) | Required | An object describing a specific location with Latitude and Longitude in decimal degrees. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "northeast": {
    "lat": 194.96,
    "lng": 27.5,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "southwest": {
    "lat": 1.22,
    "lng": 166.24,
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

