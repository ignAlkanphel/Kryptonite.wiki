ID: `kryptonite:prevent_totem_use`

Prevents the entity from using a Totem of Undying.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the entity when totem use is prevented. | false | / |
| `damage_conditions` | Damage Condition, Damage Condition[] | If specified, totem use is only prevented when these damage conditions are fulfilled. | false | / |
| `hands` | `"main_hand" "off_hand"` | Which hand(s) the totem must be in. | false | [MAIN_HAND, OFF_HAND] |

### Examples

```json
{
    "type": "kryptonite:prevent_totem_use",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Prevented the use of a totem!"
    }
}
```

This example will prevent a totem being activated and run a command when it is.

```json
{
    "type": "kryptonite:prevent_totem_use",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Prevented totem use because you died via by Iron Golem!"
    },
    "damage_conditions": {
        "type": "kryptonite:attacker",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:iron_golem"
        }
    }
}
```

This example will prevent a totem being activated if the entity that has this ability was going to die from an `minecraft:iron_golem` entity