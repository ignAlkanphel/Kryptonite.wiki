ID: `kryptonite:prevent_entity_use`

Prevents the player that has this ability from "using" (right-clicking) an entity and runs actions upon being prevented. 

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that has this ability & the `target` is the entity that was "used" (right-clicked). |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, the actions will only be run if these conditions are fulfilled by either or both `actor` & `target` entities. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the actions will only be run if these conditions are fulfilled by either or both `actor` & `target` entities. | false | / |
| `held_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item used by the `actor` entity for right-clicking the `target` entity. | false | / |
| `held_item_conditions` | Item Condition, Item Condition[] | If specified, the actions will only be run if these conditions are fulfilled by the item used by the `actor' entity for right-clicking the `target` entity. | false | / |
| `result_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item that is given to the `actor` entity. | false | / |
| `result_stack` | Item Stack | If specified, this item stack will be given to the `actor` entity. | false | / |
| `hands` | `"main_hand" "off_hand"` | Determines if this ability should activate if the `actor` entity used the specified hands. | false | / |
| `action_result` | [Action Result](https://github.com/ignAlkanphel/Kryptonite/wiki/Action-Result-(Setting-Type)) | Used to indicate the result of a certain action. | false | / |
| `priority` | Integer | The run priority of this ability. Higher priorities of this ability run first. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:prevent_entity_use"
}
```

This example will prevent the player from "using" entities in general.

```json
{
    "type": "kryptonite:prevent_entity_use",
    "bientity_conditions": {
      "type": "kryptonite:target_condition",
      "conditions": {
        "type": "palladium:entity_type",
        "entity_type": "minecraft:pig"
      }
   }
}
```

This example will prevent the player from "using" a `minecraft:pig` entity.