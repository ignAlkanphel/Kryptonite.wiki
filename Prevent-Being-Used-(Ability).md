ID: `kryptonite:prevent_being_used`

Prevents other players from being able to "use" (right-click) the entity that has this ability and runs actions upon being prevented.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that did the "usage" action (right-click) & the `target` is the entity that has this ability. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will be run on either or both `actor` & `target` entities. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the actions will only be run if these conditions are fulfilled by either or both `actor` & `target` entities. | false | / |
| `held_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item used by the `actor` entity for right-clicking the `target` entity. | false | / |
| `held_item_conditions` | Item Condition, Item Condition[] | If specified, the actions will only be run if these conditions are fulfilled by the item used by the `actor` entity for right-clicking the `target` entity. | false | / |
| `result_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item that is given to the `actor` entity. | false | / |
| `result_stack` | Item Stack | If specified, this item stack will be given to the `actor` entity. | false | / |
| `hands` | `"main_hand" "off_hand"` | Determines if this ability should activate if the `actor` entity used the specified hands. | false | / |
| `action_result` | [Action Result](https://github.com/ignAlkanphel/Kryptonite/wiki/Action-Result-(Setting-Type)) | Used to indicate the result of a certain action. | false | / |
| `priority` | Integer | The run priority of this ability. Higher priorities of this ability run first. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:prevent_being_used",
    "bientity_actions": {
        "type": "kryptonite:actor_action",
        "actions": {
            "type": "palladium:run_command",
            "command": "title @s actionbar {\"text\": \"Entity cannot be interacted with!\", \"color\": \"red\"}"
        }
    }
}
```

This example will prevent being used in general, and runs a command for the `actor` when an attempt is made to.

