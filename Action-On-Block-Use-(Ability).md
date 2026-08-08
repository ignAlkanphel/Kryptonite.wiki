ID: `kryptonite:action_on_block_use`

Runs actions when the player that has this ability "uses" (right-clicks) a block.


## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | If specified, these actions will be run on the player upon using a block. | false | / |
| `block_actions` | Block Action, Block Action[] | If specified, these actions will be run on the block the player used. | false | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, only blocks that fulfill these conditions fulfilled will be affected. | false | / |
| `use_phases` | [Usage Phase](https://github.com/ignAlkanphel/Kryptonite/wiki/Usage-Phase-(Setting-Type)) | At which point the actions should be run/prevented. | false | / |
| `directions` | `"down" "up" "north" "south" "west" "east"` | If the specified actions should be run if the player tried to use a block at the specified sides of a block. | false | / |
| `held_item_actions` | Item Action, Item Action[] | If specified, the actions will be run on the item the player has used to use a block. | false | / |
| `held_item_conditions` | Item Condition, Item Condition[] | If specified, the specified actions will only be run if the item the player has used to use a block fulfills these conditions. | false | / |
| `result_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item that will be given to the player upon using a block. | false | / |
| `result_stack` | Item Stack | If specified, this item stack will be given to the player upon using a block. | false | / |
| `hands` | `"main_hand" "off_hand"` | If the specified actions should be run if the player used the specified hands when using a block. | false | / |
| `action_result` | [Action Result](https://github.com/ignAlkanphel/Kryptonite/wiki/Action-Result-(Setting-Type)) | Used to indicate the result of a certain action. | false | / |
| `priority` | Integer | The run priority of this ability. Higher priorities of this ability run first. | false | 0 |