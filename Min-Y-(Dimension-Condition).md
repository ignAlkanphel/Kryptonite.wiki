ID: `kryptonite:min_y`

Checks and compares the min Y of the dimension. This is the minimum height in which blocks can exist within the dimension.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | Integer (-2032 ~ 2031) | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:min_y",
    "comparator": "=",
    "compare_to": -64
}
```

This example will check if the min Y of the dimension is equal to the default Overworld.

```json
{
    "type": "kryptonite:height",
    "comparator": "=",
    "compare_to": 0
}
```

This example will check if the min Y of the dimension is equal to the default Nether & End.