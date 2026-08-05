ID: `kryptonite:vehicle_riding_root`

Checks whether the `actor` entity is indirectly riding the `target` entity.

| Note |
| ---- |
| In the context of this condition, the `actor` is the passenger & the entity that fulfilled the condition, while the `target` is the entity that is being indirectly ridden (at the start of the riding chain). |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, these conditions must be fulfilled by either or both the `actor` & and `target` entities. | false | / |

### Examples

```json
{
    "type": "kryptonite:vehicle_riding_root"
}
```

This example will check if the `actor` entity is riding a vehicle in general.

```json
{
    "type": "kryptonite:vehicle_riding_root",
    "bientity_conditions": {
        "type": "kryptonite:target_condition",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:pig"
        }
    }
}
```

This example will check if the `actor` entity is riding a `minecraft:pig`. This will also check if the `actor` entity is riding the passenger(s) of the `minecraft:pig`.

