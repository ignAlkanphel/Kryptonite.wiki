ID: `kryptonite:component`

Checks if an item has the specified data components. <br><br>
Leave one empty `"minecraft:damage_resistant": {}` to check if the component simply exists on the item.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `components` | Data Component | The components to check. | false | / |


### Examples

```json
{
    "components": {
        "minecraft:food": {}
    }
}
```

This example will check if the item has the `minecraft:food` component in general.

```json
{
    "components": {
        "minecraft:rarity": "epic",
        "minecraft:damage_resistant": {
            "types": "#minecraft:is_fire"
        }
    }
}
```

This example will check if the item has a component that makes it damage resistant to fire and is of the `epic` rarity.
