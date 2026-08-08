ID: `kryptonite:vehicle_riding_recursive`

Checks whether the `actor` entity is directly riding the `target` entity or the passenger(s) of the `target` entity.

| Note |
| ---- |
| In the context of this condition, the `actor` is the passenger & the entity that fulfilled the condition, while the `target` entities are the entity that is being directly ridden and the passenger(s) of the said entity. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, these conditions must be fulfilled by either or both the `actor` & `target` entities. | false | / |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | How the amount of entities currently being ridden should be compared to the specified value. | false | GREATER_THAN |
| `compare_to` | (Dynamic) Value | The value at which the amount of entities currently being ridden will be compared to. | false | 1 |

### Examples

```json
{
    "type": "kryptonite:vehicle_riding_recursive",
    "comparator": ">=",
    "compare_to": 2
}
```

This example will check if the `actor` entity is currently riding an entity directly or an entity that has one or multiple passengers, regardless of their entity type.

```json
{
    "type": "kryptonite:vehicle_riding_recursive",
    "bientity_conditions": {
        "type": "kryptonite:target_condition",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:strider"
        }
    },
    "comparator": ">=",
    "compare_to": 2
}
```

This example will check if the `actor` entity is currently riding a `minecraft:strider` directly or an entity that has `minecraft:strider` as its passengers.

