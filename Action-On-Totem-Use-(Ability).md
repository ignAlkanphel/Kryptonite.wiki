ID: `kryptonite:action_on_totem_use`

Runs actions when the entity uses a Totem of Undying to prevent death.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the entity when the totem activates. | false | / |
| `damage_conditions` | Damage Condition, Damage Condition[] | If specified, only runs the actions if these damage conditions are fulfilled by the damage source that caused the totem to be used. | false | / |
| `hands` | `"main_hand" "off_hand"` | Which hand(s) the totem must be in. | false | [MAIN_HAND, OFF_HAND] |

### Examples

```json
{
    "type": "kryptonite:action_on_totem_use",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Action on totem use!"
    }
}
```

This example will run an action when a totem is activated.

```json
{
    "type": "kryptonite:action_on_totem_use",
    "damage_conditions": {
        "type": "kryptonite:attacker",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:iron_golem"
        }
    }
}
```

This example will run an action when a totem is activated if the entity was killed by an `minecraft:iron_golem` entity.