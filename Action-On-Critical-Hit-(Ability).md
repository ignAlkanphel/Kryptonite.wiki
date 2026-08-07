ID: `kryptonite:action_on_critical_hit`

Runs actions when the entity that has this ability lands a critical hit.

| Note |
| ---- |
| In the context of this ability, the `actor` is the attacker entity & the `target` is the hit entity. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | These actions will be run upon a critical hit being dealt. | false | / |
| `bientity_actions` | Bi Action, Bi Action[] | These actions will be run upon a critical hit being dealt. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only runs the actions if these conditions are fulfilled.. | false | / |

### Examples

```json
{
    "type": "kryptonite:action_on_critical_hit",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "Action on critical hit!"
    },
    "bientity_conditions": {
      "type": "kryptonite:target_condition",
      "conditions": {
        "type": "palladium:entity_type",
        "entity_type": "minecraft:villager"
    }
}
```

This example will run a command when dealing a critical hit to a `minecraft:villager` entity.