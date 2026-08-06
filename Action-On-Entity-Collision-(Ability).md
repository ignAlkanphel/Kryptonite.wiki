ID: `kryptonite:action_on_entity_collision`

Runs actions when the entity collides with another entity.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that has this ability & the `target` is the entity being collided with. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions_on_first_tick` | Bi Action, Bi Action[] | These actions will be run on first tick while collision with an entity. | false | / |
| `bientity_actions_on_tick` | Bi Action, Bi Action[] | These actions will be run every tick while colliding with an entity. | false | / |
| `bientity_actions_on_last_tick` | Bi Action, Bi Action[] | These actions will be run on last tick while colliding with an entity. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the actions will only run if these conditions are fulfilled by either or both the `actor` & `target` entities. | false | / |
