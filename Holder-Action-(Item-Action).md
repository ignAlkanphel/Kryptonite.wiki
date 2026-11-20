ID: `kryptonite:holder_action`

Performs actions on the entity holding this item stack. Does nothing if the item has no holder.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `actions` | Action, Action[] | Action(s) performed on the holding entity. | true | / |

### Examples

```json
{
    "type": "kryptonite:holder_action",
    "actions": {
        "type": "palladium:set_on_fire",
        "duration": 60
    }
} 
```

This example will set the item stack holder on fire for 60 ticks (3 seconds).
