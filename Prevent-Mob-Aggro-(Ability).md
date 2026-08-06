ID: `kryptonite:prevent_mob_aggro`

Makes entities that are an `instanceof` Mob not aggro the entity that has this ability.

| Note |
| ---- |
| In the context of this ability, the `actor` is the mob & the `target` is the entity that has this ability. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `mob_conditions` | Condition, Condition[] | If specified, only mobs fulfilling these conditions will be affected. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only applies when fulfilling these conditions. | false | / |
| `mob_aggro_on_attack` | Boolean | If true, mobs that are attacked will be able to fight back. | false | / |
| `mob_aggro_reset` | Boolean | If true, mobs will have their aggro reset. | false | / |

### Examples

```json
{
    "type": "kryptonite:prevent_mob_aggro",
    "mob_aggro_on_attack": true
}
```

This example will prevent the `target` entity from being aggroed from ALL `actor` entities.

```json
{
    "type": "kryptonite:prevent_mob_aggro",
    "mob_conditions": {
        "type": "palladium:entity_type",
        "entity_type": "minecraft:bee"
    },
    "mob_aggro_on_attack": false,
    "mob_aggro_reset": true
}
```

This example will prevent the `target` entity from being aggroed by `minecraft:bee` `actor` entities and they will no longer be aggro if they were before this ability was enabled.