
# Latitude Longitude Literal

An object describing a specific location with Latitude and Longitude in decimal degrees.

*This model accepts additional fields of type unknown.*

## Structure

`LatitudeLongitudeLiteral`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `latitude` | `number` | Required | Latitude in decimal degrees |
| `longitude` | `number` | Required | Longitude in decimal degrees |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "latitude": 92.4,
  "longitude": 161.4,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

