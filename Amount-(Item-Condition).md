ID: `kryptonite:amount`

Checks and compares the item amount of the item stack.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | (Dynamic) Value | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:amount",
    "comparator": ">=",
    "compare_to": 10
}
```

This example will check if there are 10 or more items in the item stack.

