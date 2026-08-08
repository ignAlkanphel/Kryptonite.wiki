ID: `kryptonite:area_of_effect`

Runs the specified block actions on all blocks within a radius.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_actions` | Block Action, Block Action[] | The block actions to run on each block in range. | true | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, these conditions must be fulfilled by the blocks in the radius. | true | / |
| `shape` | [Shape](https://github.com/ignAlkanphel/Kryptonite/wiki/Shape-(Setting-Type)) | The shape of the area. | false | CUBE |
| `radius` | (Dynamic) Value | The radius of the area. | false | 16 |

### Examples

```json
{
    "type": "kryptonite:area_of_effect",
    "radius": 16,
    "shape": "cube",
    "block_actions": {
        "type": "kryptonite:modify_block_state",
        "property": "waterlogged",
        "operation": "set",
        "value": false
    }
}
```

This example will make all waterloggable blocks not waterlogged within 16 a block radius in shape of a cube.