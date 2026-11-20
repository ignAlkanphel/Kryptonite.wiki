ID: `kryptonite:cooldown`

Puts the item stack on cooldown for the holding player.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `ticks` | Integer (Dynamic) Value (0 ~ 2147483647) | Duration of the cooldown. | false | 20 |

### Examples

```json
{
    "type": "kryptonite:cooldown",
    "amount": 60
} 
```

This example will put the item stack on cooldown for 60 ticks (3 seconds).