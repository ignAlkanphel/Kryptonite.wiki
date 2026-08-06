ID: `kryptonite:prevent_totem_use`

Prevents the entity from dying. Damage that kills will instead reduce health to 1/2 a heart.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the entity when death is prevented. | false | / |
| `damage_conditions` | Damage Condition, Damage Condition[] | If specified, death is only prevented when these damage condition are fulfilled. | false | / |

### Examples

```json
{
    "type": "kryptonite:prevent_death"
}
```

This example will prevent the entity from dying in general.

```json
{
    "type": "kryptonite:prevent_death",
    "damage_conditions": {
        "type": "kryptonite:attacker",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:iron_golem"
        }
    }
}
```

This example will prevent the entity from dying if they were killed by an `minecraft:iron_golem` entity.