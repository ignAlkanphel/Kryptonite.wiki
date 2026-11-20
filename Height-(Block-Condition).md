ID: `kryptonite:height`

Checks and compares the y-axis position of the block.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | Int / Value | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:height",
    "comparator": ">=",
    "compare_to": 64
}
```

This example will check if the block's position on the y-axis is greater than or equal to 64.