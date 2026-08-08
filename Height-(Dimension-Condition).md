ID: `kryptonite:height`

Checks and compares the height of the dimension.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | Integer (16 ~ 4064) | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:height",
    "comparator": "=",
    "compare_to": 384
}
```

This example will check if the dimension height is equal to the default Overworld.

```json
{
    "type": "kryptonite:height",
    "comparator": "=",
    "compare_to": 256
}
```

This example will check if the dimension height is equal to the default Nether & End.