ID: `kryptonite:prevent_block_place`

Prevents the player from placing a block and runs actions upon being prevented.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | If specified, these entity actions will be run on the player upon being prevented from placing a block. | false | / |
| `place_to_actions` | Block Action, Block Action[] | If specified, these actions will be run at the position of the block the player tried to place. | false | / |
| `place_on_actions` | Block Action, Block Action[] | If specified, these actions will be run on the block the player tried to place a block on. | false | / |
| `place_to_conditions` | Block Condition, Block Condition[] | If specified, the actions will only be run if the block at the position of the block the player tried to place fulfills these conditions. | false | / |
| `place_on_conditions` | Block Condition, Block Condition[] | If specified, the specified actions will only be run if the block the player tried to place a block on fulfills these conditions. | false | / |
| `directions` | `"down" "up" "north" "south" "west" "east"` | If the specified actions should be run if the player tried to place a block at the specified side(s) of a block. | false | / |
| `held_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item the player has used to try to place a block. | false | / |
| `held_item_conditions` | Item Condition, Item Condition[] | If specified, the actions will only be run if these conditions are fulfilled by the item the player has used to try to place a block. | false | / |
| `result_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item that will be given to the player upon trying to place a block. | false | / |
| `result_stack` | Item Stack | If specified, the item stack will be given to the player upon trying to place a block. | false | / |
| `hands` | `"main_hand" "off_hand"` | If the specified actions should be run if the player used the specified hands when trying to place a block. | false | / |
| `action_result` | [Action Result](https://github.com/ignAlkanphel/Kryptonite/wiki/Action-Result-(Setting-Type)) | Used to indicate the result of a certain action. | false | / |
| `priority` | Integer | The run priority of this ability. Higher priorities of this ability run first. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:prevent_block_place"
}
```

This example will prevent the player from placing blocks in general.

```json
{
    "type": "kryptonite:prevent_block_place",
    "place_on_conditions": {
      "type": "kryptonite:block",
      "block": "minecraft:stone"
    },
    "directions": [
      "up",
      "down"
    ]
}
```

This example will prevent the player from placing blocks on a `minecraft:stone` block if they try to on the up and down faces of it.