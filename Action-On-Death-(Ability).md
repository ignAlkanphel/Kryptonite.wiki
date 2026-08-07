ID: `kryptonite:action_on_death`

Runs actions when the entity that has this ability dies.

| Note |
| ---- |
| In the context of this ability, the `actor` is the killer & the `target` is the entity that died. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions` | Bi Action, Bi Action[] | These actions will be run on either or both `actor` & `target` entities. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only runs the actions if these conditions are fulfilled by either or both `actor` & `target` entities. | false | / |
| `bientity_conditions` | Damage Condition, Damage Condition[] | If specified, only runs the actions if the killing damage of the `actor` entity matches these damage conditions. | false | / |
