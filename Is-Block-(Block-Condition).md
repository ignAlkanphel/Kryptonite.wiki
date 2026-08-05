ID: `kryptonite:is_block`

Checks what `instanceof` type the block is.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `instanceof` | `"air" "crop" "flower" "sapling" "vegetation" "bonemealable" "fluid" "falling" "leaves"` | The `instanceof` type. | true | / |

### Examples

```json
{
    "type": "kryptonite:timelines",
    "instanceof": "sapling"
}
```

This example will check if the block is a sapling.