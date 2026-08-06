ID: `kryptonite:action_on_item_pickup`

Runs actions upon the entity picking up an item.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that may have thrown the item & the `target` is the entity that picked up the item. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will be run on either or both `actor` & `target` entities. | false | / |
| `item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item that was picked up. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the actions will only be run if these conditions are fulfilled by either or both the `actor` & `target` entities. | false | / |
| `item_conditions` | Item Condition, Item Condition[] | If specified, the actions will only be run if these conditions are fulfilled by the item about to be picked up. | false | / |
| `priority` | Integer | The run priority of this ability. Higher priorities of this ability run first. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:action_on_item_pickup",
    "bientity_actions": {
        "type": "kryptonite:target_action",
        "actions": {
            "type": "palladium:run_command",
            "command": "say AHHH!!! PICKED UP PICKED UP!!!"
        }
    }
}
```

This example will run a command upon the entity picking up an item in general.

