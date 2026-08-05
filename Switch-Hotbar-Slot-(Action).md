ID: `kryptonite:switch_hotbar_slot`

Switches the player's selected hotbar slot.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `slot` | Integer (Dynamic) Value (0 ~ 8) | The hotbar slot to force a switch to. | true | / |

### Examples

```json
{
    "type": "kryptonite:switch_hotbar_slot",
    "slot": 0
}
```

This example will set the player's selected hotbar slot to their first.