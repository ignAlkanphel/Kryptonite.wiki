ID: `kryptonite:modify_healing`

Modifies the amount of health you get from all sources of healing (e.g natural regen, instant health effect, regeneration effect)

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `modifiers` | [Value Modifier (amount*, operation*)](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifiers-(Setting-Type)) | The modifiers to apply to the healing. | true | / |

### Examples

```json
{
    "type": "kryptonite:modify_healing",
    "modifiers": {
        "amount": 1,
        "operation": "multiply_total_additive"
    }
}
```

This example will increase all healing by double.

```json
{
    "type": "kryptonite:modify_healing",
    "modifiers": {
        "amount": -0.5,
        "operation": "multiply_total_additive"
    }
}
```

This example will reduce all healing by half.