ID: `kryptonite:or`

Allows you to group multiple block conditions into one using the OR logic. <br>
At least one of the given block conditions must be true for this one to be true aswell.

| Note |
| ---- |
| The alias for the namespace of this condition is `palladium:or` <br> The alias for the field `block_conditions` is `conditions` |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_conditions` | Block Condition, Block Condition[] | List of block conditions. | true | / |
