ID: `kryptonite:vehicle_passenger_recursive`

Checks whether the `actor` entity is directly riding the `target` entity.

| Note |
| ---- |
| In the context of this condition, the `actor` is the passenger & the entity that fulfilled the condition, while the `target` is the entity that is being ridden. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, these conditions must be fulfilled by either or both the `actor` & `target` entities. | false | / |

### Examples

```json
{
    "type": "kryptonite:vehicle_riding"
}
```

This example will check if the `actor` entity is riding a vehicle in general.

```json
{
    "type": "kryptonite:vehicle_riding",
    "bientity_conditions": {
        "type": "kryptonite:target_condition",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:minecart"
        }
    }
}
```

This example will check if the `actor` entity is currently riding a `minecraft:minecart` (`target` entity).