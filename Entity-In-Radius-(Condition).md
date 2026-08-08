ID: `kryptonite:entity_in_radius`

Checks the number of entities within a radius.

| Note |
| ---- |
| In the context of this ability, the `target` is the entity being counted. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only target entities that fulfill these conditions will be counted. | / |
| `shape` | [Shape](https://github.com/ignAlkanphel/Kryptonite/wiki/Shape-(Setting-Type)) | Shape of the area to search. | false | CUBE |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | false | GREATER_THAN |
| `compare_to` | (Dynamic) Value | Value that is being compared against | false | 1 |
| `radius` | (Dynamic) Value | The radius to search within. | true | / |

### Examples

```json
{
    "type": "kryptonite:entity_in_radius",
    "radius": 10.0,
    "comparator": ">=",
    "compare_to": 5,
    "bientity_conditions": {
      "type": "kryptonite:target_condition",
      "conditions": {
        "type": "palladium:entity_type",
        "entity_type": "minecraft:sheep"
      }
   }
}
```

This example will check if the count of `minecraft:sheep` entities within a radius of 10 is greater or equal to 5.
