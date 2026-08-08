ID: `kryptonite:fluid_height`

Checks how high specific fluid is at the entity. <br>
A fluid height of `0` means the entity is not touching fluid.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `fluid_tag` | Fluid Tag | The fluid tag to check. | false | / |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | (Dynamic) Value | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:fluid_height",
    "fluid_tag": "#minecraft:lava",
    "comparator": "=",
    "compare_to": 0
}
```

This example will check if the entity is not touching a lava fluid.