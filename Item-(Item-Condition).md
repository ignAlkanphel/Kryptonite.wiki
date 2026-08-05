ID: `kryptonite:item`

Checks whether the item is of a specified type.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `item` | Item ID(s) / Tag(s) | Item IDs or tags the block(s) must be. | true | / |

### Examples

```json
{
    "type": "kryptonite:block",
    "block": "minecraft:apple"
}
```

This example will check if the item is a `minecraft:apple` item

```json
{
    "type": "kryptonite:item",
    "item": {
        "type": "neoforge:or",
        "values": [
            "#minecraft:arrows",
            "minecraft:apple"
        ]
    }
}
```

This example will check if the item is a `minecraft:apple` item OR an item in the tag `#minecraft:arrows (data\minecraft\tags\item\`