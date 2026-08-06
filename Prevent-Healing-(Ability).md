ID: `kryptonite:prevent_healing`

Prevents the entity from healing via "natural" means (e.g. the `minecraft:natural_health_regeneration` game rule).

| Note |
| ---- |
| In the context of this condition, the `actor` entity/entities is/are the passenger(s) (and its passengers' passengers) and the `target` is the entity that fulfilled the condition. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `full_prevention` | (Dynamic) Value | If true, healing from things like potion effects will also be prevented. | false | false |