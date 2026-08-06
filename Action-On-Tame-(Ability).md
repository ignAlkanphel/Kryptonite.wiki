ID: `kryptonite:action_on_tame`

Runs actions when the player tames an animal.

| Note |
| ---- |
| In the context of this ability, the `actor` is the player taming the animal & `target` the animal being tamed. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the player that tamed the animal. | false | / |
| `bientity_actions` | Bi Action, Bi Action[] | These actions will run on either or both `actor` & `target` entities. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the actions will only be run if these conditions are fulfilled by either or both the `actor` & `target` entities. | false | / |