ID: `kryptonite:block_instanceof`

Checks what `instanceof` type the block is.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `instanceof` | `"air" "crop" "flower" "sapling" "vegetation" "bonemealable" "fluid" "falling" "leaves"` | The `instanceof` type. | true | / |

### Examples

```json
{
    "type": "kryptonite:block_instanceof",
    "instanceof": "sapling"
}
```

This example will check if the block is a sapling.