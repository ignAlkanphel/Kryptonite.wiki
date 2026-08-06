ID: `kryptonite:prevent_critical_hit`

Prevents critical hits being dealt.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that dealt the critical hit & `target` the entity that was hit. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `apply_to` | `"self" "other"` | If to prevent critical hits when attacking (`self`) or when being attacked (`other`). | true | / |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will be run on either or both the `actor` & `target` entities upon preventing critical hits. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the ability will only prevent critical hits if these conditions are fulfilled by either or both the `actor` & the `target` entities. | false | / |

### Examples

```json
{
    "type": "kryptonite:prevent_critical_hit",
    "apply_to": "self"
}
```

This example will prevent you from dealing critical hits in general.

```json
{
    "type": "kryptonite:prevent_critical_hit",
    "apply_to": "other"
}
```

This example will prevent other entities from dealing critical hits to you in general.

```json
{
    "type": "kryptonite:prevent_critical_hit",
    "apply_to": "self",
    "bientity_actions": {
        "type": "kryptonite:actor_action",
        "actions": {
            "type": "palladium:run_command",
            "command": "title @s actionbar {\"text\": \"Cannot deal critical hits!\", \"color\": \"red\"}"
        }
    },
    "bientity_conditions": {
        "type": "kryptonite:target_condition",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:villager"
        }
    }
}
```

This example will prevent you from dealing critical hits to the `target` entity `minecraft:villager` and run a command on you (the `actor`) when it is prevented.