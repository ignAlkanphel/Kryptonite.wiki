ID: `kryptonite:action_on_entity_use`

Runs actions when a player "uses" (right-clicks) an entity.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that did the "usage" action & the `target` is the entity that was "used". <br><br> Which one of them needs to have this ability is determined by `target_used`. |

In Apoli terms for the `target_used` parameter: `actor` would be for "Action On Entity Use", and `target` would be for "Action On Being Used"

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `target_used` | `"actor" "target"` | Determines which entity needs to have this ability. If `actor`, the actions run when the entity with this ability `uses` an entity. If `target`, the actions run when the entity with this ability is `used` by an entity. | false | `"actor"` |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will be run on either or both the `actor` & `target` entities. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the specified actions will only be run if these conditions are fulfilled by either or both `actor` & `target` entities. | false | / |
| `held_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item used by the `actor` entity for right-clicking the `target` entity. | false | / |
| `held_item_conditions` | Item Condition, Item Condition[] | If specified, the specified actions will only be run if these conditions are fulfilled by the item used by the `actor` entity for right-clicking the `target` entity. | false | / |
| `result_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item that is given to the `actor` entity. | false | / |
| `result_stack` | Item Stack | If specified, this item stack will be given to the `actor` entity. | false | / |
| `hands` | `"main_hand" "off_hand"` | If the ability should be enabled if the `actor` entity used the specified hands. | false | / |
| `action_result` | [Action Result](https://github.com/ignAlkanphel/Kryptonite/wiki/Action-Result-(Setting-Type)) | Used to indicate the result of a certain action. | false | / |
| `priority` | Integer | The run priority of this ability. Higher priorities of this ability run first. | false | 0 |