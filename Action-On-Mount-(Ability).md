ID: `kryptonite:action_on_mount`

Runs actions when the entity mounts (or dismounts) a vehicle.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that has this ability & `target` mounted vehicle. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the entity that mounted the vehicle. | false | / |
| `bientity_actions` | Bi Action, Bi Action[] | These actions will run on either or both `actor` & `target` entities. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the actions will only be run if these conditions are fulfilled by either or both the `actor` & `target` entities. | false | / |
| `switch_to_dismount` | Boolean | If true, this ability will instead run when the entity dismounts a vehicle. | false | false |

### Examples

```json
{
    "type": "kryptonite:action_on_mount",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Action on mount!"
    },
    "bientity_conditions": {
        "type": "kryptonite:target_condition",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:oak_boat"
        }
    }
}
```

This example will run a command when the `actor` entity mounts a `target` `minecraft:oak_boat` entity.

```json
{
    "type": "kryptonite:action_on_mount",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Action on dismount!"
    },
    "bientity_conditions": {
        "type": "kryptonite:target_condition",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:oak_boat"
        }
    },
    "switch_to_dismount": true
}
```

This example will run a command when the `actor` entity dismounts a `target` `minecraft:oak_boat` entity.