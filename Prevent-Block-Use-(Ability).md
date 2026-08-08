ID: `kryptonite:prevent_block_use`

Prevents the usage of blocks for the player that has this ability. Preventing the "usage" of a block means that the player won't be able to interact (right-click) with said block.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | If specified, these actions will be run on the player upon being prevented from using a block. | false | / |
| `block_actions` | Block Action, Block Action[] | If specified, these actions will be run on the block the player tried to use. | false | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, the actions will only be run if the block at the position of the block the player tried to use fulfills these conditions. | false | / |
| `use_phases` | [Usage Phase](https://github.com/ignAlkanphel/Kryptonite/wiki/Usage-Phase-(Setting-Type)) | At which point the actions should be run/prevented by just simply interacting with a block or using an item to interact with a block. | false | / |
| `directions` | `"down" "up" "north" "south" "west" "east"` | If the specified actions should be run if the player tried to use a block at the specified sides of a block. | false | / |
| `held_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item the player has used to try and use a block. | false | / |
| `held_item_conditions` | Item Condition, Item Condition[] | If specified, the actions will only be run if these conditions are fulfilled by the item the player has used to try and use a block. | false | / |
| `result_item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item that will be given to the player upon trying to use a block. | false | / |
| `result_stack` | Item Stack | If specified, the item stack will be given to the player upon trying to use a block. | false | / |
| `hands` | `"main_hand" "off_hand"` | If the specified actions should be run if the player used the specified hands while trying to use a block. | false | / |
| `action_result` | [Action Result](https://github.com/ignAlkanphel/Kryptonite/wiki/Action-Result-(Setting-Type)) | Used to indicate the result of a certain action. | false | / |
| `priority` | Integer | The run priority of this ability. Higher priorities of this ability run first. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:prevent_block_use"
}
```

This example will prevent the player from using blocks in general.

```json
{
    "type": "kryptonite:prevent_block_use",
    "entity_actions": {
      "type": "palladium:run_command",
      "command": "tellraw @s {\"text\": \"Cannot use Crafting Table!\", \"color\": \"red\"}"
    },
    "block_conditions": {
      "type": "kryptonite:block",
      "block": "minecraft:crafting_table"
}
```

This example will prevent the player from using a `minecraft:crafting_table` block and run a command when they attempt to.

```json
{
    "type": "kryptonite:prevent_block_use",
    "block_conditions": [
      {
        "type": "kryptonite:block",
        "block": "minecraft:chest"
      },
      {
        "type": "kryptonite:nbt",
        "nbt": {
          "Items": [],
          "CustomName": "Test Chest"
        }
     }
  ]
}
```

This example will prevent the player from using a `minecraft:chest` block that has the custom name of `Test Chest` along with no items inside.