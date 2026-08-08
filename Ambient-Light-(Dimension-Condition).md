ID: `kryptonite:ambient_light`

Checks and compares the ambient light level of the dimension.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | Float | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:ambient_light",
    "comparator": "=",
    "compare_to": 0.0
} 
```

This example will check if the ambient light is equal to the default Overworld settings.

```json
{
    "type": "kryptonite:ambient_light",
    "comparator": "=",
    "compare_to": 0.25
} 
```

This example will check if the ambient light is equal to the default End settings.