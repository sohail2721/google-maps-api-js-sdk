
# Place Opening Hours Period

*This model accepts additional fields of type unknown.*

## Structure

`PlaceOpeningHoursPeriod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `open` | [`PlaceOpeningHoursPeriodDetail`](../../doc/models/place-opening-hours-period-detail.md) | Required | - |
| `close` | [`PlaceOpeningHoursPeriodDetail \| undefined`](../../doc/models/place-opening-hours-period-detail.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "open": {
    "day": 0.52,
    "time": "1700",
    "date": "date8",
    "truncated": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "close": {
    "date": "date4",
    "day": 26.5,
    "time": "time8",
    "truncated": false,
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

