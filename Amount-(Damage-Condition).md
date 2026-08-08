ID: `kryptonite:amount`

Checks whether the damage is of a specified amount.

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
    "compare_to": 5
}
```

This example will check if the damage was greater than or equal to 5.
