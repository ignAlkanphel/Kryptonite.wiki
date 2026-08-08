ID: `kryptonite:action_when_hit`

Runs actions when the entity that has this ability has been hit by another entity.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that hit & `target` is the ability holder. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will run on either or both `actor` & `target` entities. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the actions will only be run if these conditions are fulfilled by either or both `actor` & `target` entities. | false | / |
| `damage_conditions` | Damage Condition, Damage Condition[] | If specified, the actions will only run if these damage conditions are fulfilled by the damage dealt by the `actor` entity. | false | / |
