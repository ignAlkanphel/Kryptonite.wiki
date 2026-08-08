ID: `kryptonite:and`

Allows you to group multiple dimension conditions into one using the AND logic. <br>
All of the given dimension conditions must be true for this one to be true aswell.

| Note |
| ---- |
| The alias for the namespace of this condition is `palladium:and` <br> The alias for the field `dimension_conditions` is `conditions` |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `dimension_conditions` | Dimension Condition, Dimension Condition[] | List of dimension conditions. | true | / |