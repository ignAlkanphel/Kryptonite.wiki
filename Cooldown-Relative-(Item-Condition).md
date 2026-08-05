ID: `kryptonite:cooldown_relative`

Checks and compares the current cooldown progress of the item stack relative to its total cooldown by percentage. <br><br>
The formula is `remainingCooldown / totalCooldown`.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | `"=" "!=" "<" ">" "<=" ">="` | Comparison operator being used | true | / |
| `compare_to` | (Dynamic) Value | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:durability_relative",
    "comparator": ">=",
    "compare_to": 0.9
}
```

This example will check if the item has a durability of 90% or greater.