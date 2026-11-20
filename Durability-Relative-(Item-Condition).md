ID: `kryptonite:durability_relative`

Checks and compares the current durability of the item relative to its max durability by percentage. <br><br>
The formula is `currentDurability / maxDurability`

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | Float (Dynamic) Value (0.0 ~ 1.0) | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:durability_relative",
    "comparator": ">=",
    "compare_to": 0.9
}
```

This example will check if the item has a durability of 90% or greater.