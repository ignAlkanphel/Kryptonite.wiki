ID: `kryptonite:calendar`

Checks the current real-life date and time. Omitted fields are ignored.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `year` | Integer (Dynamic) Value (1 ~ 999999999) | The year to match. | false | / |
| `month` | Integer (Dynamic) Value (1 ~ 12) | The month to match. | false | / |
| `day` | Integer (Dynamic) Value (1 ~ 31) | The day to match. | false | / |
| `hour` | Integer (Dynamic) Value (0 ~ 23) | The hour to match. | false | / |
| `minute` | Integer (Dynamic) Value (0 ~ 59) | The minute to match. | false | / |
| `second` | Integer (Dynamic) Value (0 ~ 59) | The second to match. | false | / |

### Examples

```json
{
    "type": "kryptonite:calendar",
    "month": 7,
    "day": 8
}
```

This example will check if the date is equal to July 8th.