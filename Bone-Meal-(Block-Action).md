ID: `kryptonite:bone_meal`

Applies the "minecraft:bone_meal" item to the target block as if a dispenser or player used it on a block.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `show_effects` | Boolean | If true, particles/effects will be shown when applying. | false | true |

### Examples

```json
{
    "type": "kryptonite:bone_meal",
    "show_effects": false
}
```

This example will bone meal the target block without particles/effects.
