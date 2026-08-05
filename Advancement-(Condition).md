ID: `kryptonite:advancement`

Checks if the player has completed a specific advancement.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `advancement` | Identifier, Identifier[] | The namespace and ID(s) of the advancement(s) to check. May be a single identifier or a list. All listed advancements must be completed. | true | / |

### Examples

```json
{
    "type": "kryptonite:advancement",
    "advancement": "minecraft:story/mine_stone"
}
```

This example will check is the player has the advancements `minecraft:story/mine_stone` completed.

```json
{
    "type": "kryptonite:advancement",
    "advancement": [
        "minecraft:story/mine_stone",
        "minecraft:story/smelt_iron"
    ]
}
```

This example will check is the player has the advancements `minecraft:story/mine_stone` AND `minecraft:story/smelt_iron` completed.