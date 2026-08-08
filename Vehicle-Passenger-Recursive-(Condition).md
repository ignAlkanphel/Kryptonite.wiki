ID: `kryptonite:vehicle_passenger_recursive`

Checks how many passengers (including the passengers' passengers) are currently riding the entity.

| Note |
| ---- |
| In the context of this condition, the `actor` entity/entities is/are the passenger(s) (and its passengers' passengers) and the `target` is the entity that fulfilled the condition. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only increase the amount of passengers if either or both the `actor` entity/entities and the `target` entity fulfills these conditions. | false | / |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | How the amount of passengers (including the passengers' passengers) of the entity should be compared to the specified value. | false | GREATER_THAN |
| `compare_to` | (Dynamic) Value | The value at which the amount of passengers (including the passengers' passengers) of the entity will be compared to. | false | 1 |

### Examples

```json
{
    "type": "kryptonite:vehicle_passenger_recursive",
    "bientity_conditions": {
        "type": "kryptonite:actor_condition",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:armor_stand"
        }
    },
    "comparator": ">=",
    "compare_to": 2
}
```

This example will check if the target entity is being ridden by an armor stand that is also being ridden by an armor stand (and so on).