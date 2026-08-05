ID: `kryptonite:adjacent`

Checks and compares whether a specified amount of blocks adjacent to the block in question fulfills the block conditions.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `adjacent_conditions` | Block Condition, Block Condition[] | The block conditions that must be fulfilled by adjacent blocks to count towards the check. | true | / |
| `comparator` | `"=" "!=" "<" ">" "<=" ">="` | Comparison operator being used | true | / |
| `compare_to` | (Dynamic) Value | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:adjacent",
    "adjacent_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:iron_ore"
    },
    "comparator": ">=",
    "compare_to": 4
}
```

This example will check if there are 4 or more `minecraft:iron_ore` blocks next to the block in question.