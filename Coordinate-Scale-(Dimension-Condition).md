ID: `kryptonite:coordinate_scale`

Checks and compares the coordinate scale of the dimension.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | `"=" "!=" "<" ">" "<=" ">="` | Comparison operator being used | true | / |
| `compare_to` | Double | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:coordinate_scale",
    "comparator": "=",
    "compare_to": 8.0
}
```

This example will check if the coordinate scale is equal to the default Nether dimension settings.

```json
{
    "type": "kryptonite:coordinate_scale",
    "comparator": "=",
    "compare_to": 1.0
}
```

This example will check if the coordinate scale is equal to the default Overworld & End dimension settings.