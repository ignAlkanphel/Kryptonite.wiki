ID: `kryptonite:action_on_hit`

Runs actions when the entity that has this ability hits another entity.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that has this ability & the `target` is the hit entity. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will run on either or both `actor` & `target` entities. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the actions will only be run if these conditions are fulfilled by either or both `actor` & `target` entities. | false | / |
| `damage_conditions` | Damage Condition, Damage Condition[] | If specified, the actions will only run if these damage conditions are fulfilled by the damage dealt by the `actor` entity. | false | / |

### Examples

```json
{
    "type": "kryptonite:action_on_hit",
    "bientity_actions": {
      "type": "kryptonite:actor_action",
      "actions": {
        "type": "kryptonite:add_velocity",
        "velocity": {
          "y": -0.1,
          "z": -0.5
        },
        "space": "local",
        "set": true
    }
}
```

This example will make the entity that has this ability get knocked back when hitting another entity.

```json
{
    "type": "kryptonite:action_on_hit",
    "bientity_actions": {
      "type": "kryptonite:actor_action",
      "actions": {
        "type": "kryptonite:add_velocity",
        "velocity": {
          "z": 0.5
        },
        "space": "local_horizontal_normalized",
        "set": true
    }
}
```

This example will make the entity that has this ability get knocked forward when hitting another entity.
