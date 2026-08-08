ID: `kryptonite:action_when_damage_taken`

Runs actions on the entity that has this ability if damage was taken.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run upon taking damage. | true | / |
| `place_on_conditions` | Damage Condition, Damage Condition[] | If specified, only runs the actions if the damage matches these damage conditions. | false | / |

### Examples

```json
{
    "type": "kryptonite:action_when_damage_taken",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say I'm feeling spicy!"
    },
    "damage_conditions": {
        "type": "kryptonite:damage_type",
        "damage_type": "#minecraft:is_fire"
    }
}
```

This example will run a command on the entity when they take fire damage.