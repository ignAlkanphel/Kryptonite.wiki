ID: `kryptonite:actor_action`

Runs actions on the actor entity.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `actions` | Action, Action[] | The actions to run on the actor entity. | true | / |

### Examples

```json
{
    "type": "kryptonite:actor_action",
    "actions": {
        "type": "palladium:set_on_fire",
        "duration": 60
    }
} 
```

This example will set the actor entity on fire for 60 ticks (3 seconds).