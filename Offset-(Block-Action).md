ID: `kryptonite:offset`

Runs block actions with an offset position relative to the original block.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_actions` | Block Action, Block Action[] | Block action(s) performed at the offset position. | true | / |
| `x` | (Dynamic) Value | How much to offset the position on the X axis. | false | 0 |
| `y` | (Dynamic) Value | How much to offset the position on the Y axis. | false | 0 |
| `z` | (Dynamic) Value | How much to offset the position on the Z axis. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:offset",
    "block_actions": {
        "type": "kryptonite:bone_meal"
    }
    "y": 1
}
```

This example will offset the [Bone Meal (Block Action)](https://github.com/ignAlkanphel/Kryptonite/wiki/Bone-Meal-(Block-Action)) by 1 in the positive y-axis, 1 block above where it would be otherwise.