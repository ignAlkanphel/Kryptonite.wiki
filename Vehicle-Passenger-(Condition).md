ID: `kryptonite:vehicle_passenger`

Checks how many passengers are currently riding the entity.

| Note |
| ---- |
| In the context of this condition, the `actor` entity/entities is/are the passenger(s) and the `target` is the entity that fulfilled the condition. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only increase the amount of passengers if either or both the `actor` entity/entities and the `target` entity fulfill the conditions. | false | / |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | How the amount of passengers of the entity should be compared to the specified value. | false | GREATER_OR_EQUAL |
| `compare_to` | (Dynamic) Value | The value at which the amount of passengers of the entity will be compared to. | false | 1 |

