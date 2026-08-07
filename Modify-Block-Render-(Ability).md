ID: `kryptonite:modify_block_render`

Modifies how a block would look like to the player that has this ability.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_conditions` | Block Condition, Block Condition[] | If specified, only blocks fulfilling these conditions will have their rendering modified. | false | / |
| `block_state` | Block State | The block state to render in place of the specified block. | true | / |
| `chunk_mode` | `"refresh_all", "refresh_visible"` | How the block visuals are updated on the client. Mode `refresh_all` reloads all chunks again. Mode `refresh_visible` updates currently visible chunks in sections & is less performance taxing due to that. Regardless of which, `refresh_all` activates on the last tick of the ability. | true | / |

### Examples

```json
{
    "type": "kryptonite:modify_block_render",
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:diamond_ore"
    },
    "block_state": {
        "Name": "minecraft:diamond_block"
    }
}
```

This example will make `minecraft:diamond_ore` blocks look like `minecraft:diamond_block` blocks.