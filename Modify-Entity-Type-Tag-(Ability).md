ID: `kryptonite:modify_entity_type_tag`

Makes the entity be apart of the specified entity type tag (including sub-tags).

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `tag` | Entity Type Tag | The specified entity type tag. | true | / |

### Examples

```json
{
    "type": "kryptonite:modify_entity_type_tag",
    "tag": "minecraft:powder_snow_walkable_mobs"
}
```

This example will add the entity to the entity type tag `#minecraft_powder_snow_walkable_mobs (data\minecraft\tags\entity_type\)` and allow them to walk on `minecraft:powder_snow` blocks without sinking.