ID: `kryptonite:display_item_activation`

Triggers an item to animate on the screen like when a Totem of Undying is activated.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `item` | Item | The item to use for the animation. | true | / |

### Examples

```json
{
    "type": "kryptonite:display_item_activation",
    "item": "minecraft:book"
}
```

This example will display an animated 'minecraft:book' item on the screen just like when a Totem of Undying is activated.