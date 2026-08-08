ID: `kryptonite:coordinate_scale`

Checks and compares the coordinate scale of the dimension.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | Double | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:coordinate_scale",
    "comparator": "=",
    "compare_to": 8.0
}
```

This example will check if the coordinate scale is equal to the default Nether.

```json
{
    "type": "kryptonite:coordinate_scale",
    "comparator": "=",
    "compare_to": 1.0
}
```

This example will check if the coordinate scale is equal to the default Overworld & End.