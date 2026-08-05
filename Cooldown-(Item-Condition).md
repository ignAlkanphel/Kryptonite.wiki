ID: `kryptonite:cooldown`

Checks and compares the remaining cooldown duration of the item stack in ticks for the holding player.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | `"=" "!=" "<" ">" "<=" ">="` | Comparison operator being used | true | / |
| `compare_to` | (Dynamic) Value | Cooldown duration in ticks to compare against. | true | / |

### Examples

```json
{
    "type": "kryptonite:durability",
    "comparator": "<=",
    "compare_to": 100
}
```

This example will check if the item has a durability of 100 or less.