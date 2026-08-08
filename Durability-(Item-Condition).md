ID: `kryptonite:durability`

Checks and compares the current durability of the item.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | (Dynamic) Value | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:durability",
    "comparator": "<=",
    "compare_to": 100
}
```

This example will check if the item has a durability of 100 or less.