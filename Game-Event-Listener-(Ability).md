ID: `kryptonite:game_event_listener`

Runs actions upon entities emitting game events.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that emitted the game events & the `target` is the entity that has this ability. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will be run on either or both the `actor` & `target` entities. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only applies when these conditions are fulfilled by either or both the `actor` & `target` entities. | false | / |
| `block_actions` | Block Action, Block Action[] | If specified, these actions will be run on the block being stood on by the entity detecting the game events. | false | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, the block actions will only run when these conditions are fulfilled by the block being stood on by the entity detecting the game events. | false | / |
| `game_events` | Game Event ID(s) / Tag(s) | If specified, the specified actions will only run when these game events are triggered. | false | / |
| `delivery_mode` | `"unspecified" "by_distance"` | Whether game events trigger the actions to run regardless of distance or only when they occur within the specified range. | false | BY_DISTANCE |
| `range` | (Dynamic) Value | The range that game events will be detected within. | false | 16 |

