ID: `kryptonite:action_on_block_break`

Runs actions when the player that has this ability breaks a block.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the player that broke the block. | false | / |
| `block_actions` | Block Action, Block Action[] | The block actions to run at the broken block position. | false | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, only runs if the broken block fulfills these block conditions. | false | / |
| `only_when_harvested` | Boolean | If true, only runs when the block was successfully harvested (using correct tool for drops). | false | false |

### Examples

```json
{
    "type": "kryptonite:action_on_block_break",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say A block was broken!"
    }
}
```

This example will run a command on the player upon them breaking any block.

```json
{
    "type": "kryptonite:action_on_block_break",
    "block_actions": {
        "type": "kryptonite:set_block",
        "block": {
            "Properties": {
                "level": "0"
            },
            "Name": "minecraft:lava"
        }
    },
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:magma_block"
    }
}
```

This example will make it so breaking a `minecraft:magma_block` will be replaced with a `minecraft:lava` block if broken.