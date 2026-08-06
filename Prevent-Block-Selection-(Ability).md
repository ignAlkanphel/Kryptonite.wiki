ID: `kryptonite:prevent_block_selection`

Prevents the selection of blocks. <br><br>
The player won't be able to mine or interact with said blocks; meaning actions will pass through to whatever is behind said blocks.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_conditions` | Block Condition, Block Condition[] | If specified, only prevents selection of blocks that fulfill these block conditions. | false | / |
| `visual_only` | (Dynamic) Value | If true, the ability will be purely visual. | false | false |

### Examples

```json
{
    "type": "kryptonite:prevent_block_selection",
    "visual_only": false
}
```

This example will prevent the selection of ALL blocks.

```json
{
    "type": "kryptonite:prevent_block_selection",
    "visual_only": true
}
```

This example will prevent the VISUAL selection outline of ALL blocks.

```json
{
    "type": "kryptonite:prevent_block_selection",
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "#minecraft:leaves"
    },
    "visual_only": false
}
```

This example will prevent the selection of blocks in the tag `#minecraft:leaves (data\minecraft\tags\block\)`.
