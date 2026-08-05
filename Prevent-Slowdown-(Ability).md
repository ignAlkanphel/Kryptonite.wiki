ID: `kryptonite:prevent_slowdown`

Prevents the player that has this ability from moving slower because of various things.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `modes` | `"block" "item" "water" "crouching" "hunger"` | What is prevented from slowing you down. | false | / |
| `blocks` | `"honey_block" "soul_sand" "slime_block" "cobweb" "sweet_berry_bush"` | The blocks to prevent from slowing you down if `mode` contains `block`. | false | / |

### Examples

```json
{
    "type": "kryptonite:prevent_slowdown",
    "modes": [
        "water"
    ]
}
```

This example will water act like air for the player.
