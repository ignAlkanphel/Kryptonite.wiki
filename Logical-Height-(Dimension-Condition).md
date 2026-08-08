ID: `kryptonite:logical_height`

Checks and compares the logical height of the dimension.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | Integer (0 ~ 4064) | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:logical_height",
    "comparator": "=",
    "compare_to": 384
}
```

This example will check if the logical height of the dimension is equal to the default Overworld.

```json
{
    "type": "kryptonite:height",
    "comparator": "=",
    "compare_to": 128
}
```

This example will check if the logical height of the dimension is equal to the default Nether.