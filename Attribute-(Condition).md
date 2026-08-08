ID: `kryptonite:attribute`

Checks and compares the attribute value of the entity.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `attribute` | Attribute ID | The id of the attribute to check. | true | / |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | (Dynamic) Value | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:attribute",
    "attribute": "minecraft:attack_damage",
    "comparator": ">=",
    "compare_to": 10
}
```

This example will check if the entity's `minecraft:attack_damage` attribute is greater than or equal to 10.