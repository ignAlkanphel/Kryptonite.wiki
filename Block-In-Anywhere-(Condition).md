ID: `kryptonite:block_in_anywhere`

Checks how many blocks are overlapping with the entity's eyes or feet.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_conditions` | Block Condition, Block Condition[] | If specified, these conditions must be fulfilled for the overlapping blocks. | false | / |
| `comparator` | `"=" "!=" "<" ">" "<=" ">="` | Comparison operator being used | false | GREATER_OR_EQUAL |
| `compare_to` | (Dynamic) Value | Value that is being compared against | false | 1 |

### Examples

```json
{
    "type": "kryptonite:block_in_anywhere",
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "#minecraft:flowers"
    },
    "comparator": ">",
    "compare_to": 1
}
```

This example will check if the entity is currently inside a two-block tall foliage block that belongs in the tag `#minecraft:flowers (data\minecraft\tags\block\flowers.json)`. For example, a `minecraft:rose_bush` or `minecraft:sunflower`