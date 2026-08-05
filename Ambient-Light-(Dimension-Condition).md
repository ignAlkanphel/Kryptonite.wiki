ID: `kryptonite:ambient_light`

Checks the ambient light level of the current dimension.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | `"=" "!=" "<" ">" "<=" ">="` | Comparison operator being used | true | / |
| `compare_to` | Float | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:ambient_light",
    "comparator": "=",
    "compare_to": 0.0
} 
```

This example will check if the ambient light is equal to the vanilla overworld settings.

```json
{
    "type": "kryptonite:ambient_light",
    "comparator": "=",
    "compare_to": 0.25
} 
```

This example will check if the ambient light is equal to the vanilla end settings.