ID: `kryptonite:distance`

Compares the distance between the actor & target entities.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | (Dynamic) Value | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:distance",
    "comparator": "<=",
    "compare_to": 10
}
```

This example will check if the target entity is within 10 blocks relative from the actor entity.