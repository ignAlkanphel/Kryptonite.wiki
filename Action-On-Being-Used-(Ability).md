ID: `kryptonite:action_on_being_used`

Runs actions when a player "uses" (right-clicks) the entity that has this ability.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that did the "usage" action (right-click) & the `target` is the entity that has the power. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will be run on either or both the `actor` & `target` entities. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the specified actions will only be run if these conditions are fulfilled by either or both `actor` and `target` entities. | false | / |
| `held_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item used by the `actor` entity for right-clicking the `target` entity. | false | / |
| `held_item_conditions` | Item Condition, Item Condition[] | If specified, the specified actions will only be run if these condition are fulfilled by the item used by the `actor` entity for right-clicking the `target` entity. | false | / |
| `result_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item that is given to the `actor` entity. | false | / |
| `result_stack` | Item Stack | If specified, this item stack will be given to the `actor` entity. | false | / |
| `hands` | `"main_hand" "off_hand"` | If the ability should be enabled if the `actor` entity used the specified hands. | false | / |
| `action_result` | [Action Result](https://github.com/ignAlkanphel/Kryptonite/wiki/Action-Result-(Setting-Type)) | Used to indicate the result of a certain action. | false | / |
| `priority` | Integer | The run priority of this ability. Higher priorities of this ability run first. | false | 0 |