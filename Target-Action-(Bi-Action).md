ID: `kryptonite:target_action`

Runs actions on the target entity.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `actions` | Action, Action[] | The actions to run on the target entity. | true | / |

### Examples

```json
{
    "type": "kryptonite:target_action",
    "actions": {
        "type": "palladium:set_on_fire",
        "duration": 60
    }
} 
```

This example will set the target entity on fire for 60 ticks (3 seconds).