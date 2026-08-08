ID: `kryptonite:prevent_sleeping`

Allows preventing the (server) player from sleeping.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_conditions` | Block Condition, Block Condition[] | If specified, only prevents sleep when the bed block fulfills these conditions. | false | / |
| `set_spawn` | Boolean | If the spawn point of the player is set upon using a bed while being prevented. | false | false |
| `message` | String | The message that will be shown when sleep is prevented. | false | `Sleep is being prevented via ability!` |
| `priority` | Integer | The priority of which this ability will prevent the player to sleep, set their spawn and display a message. The ability with the highest priority and `set_spawn` set to true will be prioritized. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:prevent_sleeping",
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:yellow_bed"
    },
    "message": "You cannot sleep in a yellow bed!"
}
```

This example will prevent the player from sleeping in a `minecraft:yellow_bed` block, and display a message when they attempt to.