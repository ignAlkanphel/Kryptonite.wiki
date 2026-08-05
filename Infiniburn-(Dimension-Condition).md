Checks the infiniburn block tag used by the dimension, which makes fire burn on those blocks indefinitely.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `infiniburn` | Block Tag | The infiniburn block tag to check. | true | / |

### Examples

```json
{
    "type": "kryptonite:infiniburn",
    "infiniburn": "#minecraft:infiniburn_overworld"
}
```

This example will check if the infiniburn block tag is `#minecraft:infiniburn_overworld (data/minecraft/tags/block/infiniburn_overworld.json)`