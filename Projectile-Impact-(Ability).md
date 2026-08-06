ID: `kryptonite:projectile_impact`

Runs actions when a projectile impacts the entity.

| Note |
| ---- |
| In the context of this ability, the `actor` is the ability holder & `target` the projectile/shooter. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action [] | These actions will run on the entity being hit. | false | / |
| `bientity_actions` | Action, Action [] | These actions will run on the entity being hit AND the projectile's shooter. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only enables when these conditions are fulfilled. | false | / |
| `projectile_actions` | Bi Action, Bi Action[] | These actions will run on the entity being hit and the projectile's shooter. | false | / |
| `projectile_conditions` | Bi Condition, Bi Condition[] | If specified, only enables when these conditions are fulfilled by the projectile itself. | false | / |
| `impact_result` | `"default" "ignore" "discard"` | How the projectile is processed upon impact. `default` is vanilla, `ignore` will make the projectile phase through you, & `discard` will destroy the projectile upon hitting you. | false | DEFAULT |