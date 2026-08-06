ID: `kryptonite:intangibility`

Makes the entity intangible to certain blocks.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `vertical_conditions` | Condition, Condition[] | If specified, the entity will only phase downward (vertically) through blocks if these conditions are fulfilled. | false | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, only blocks fulfilling these conditions are phased through. If omitted, all blocks are phased through. | false | / |
| `render_type` | `"default" "blindness" "none"` | How the environment is rendered while phasing through blocks. | false | DEFAULT |
| `blacklist` | Boolean | If true, the `block_conditions` field will instead decide which blocks the entity can NOT phase through. | false | false |

### Examples

```json
{
    "type": "kryptonite:intangibility",
    "block_conditions": {
      "type": "kryptonite:or",
       "conditions": [
         {"type": "kryptonite:block", "block": "minecraft:tripwire"},
         {"type": "kryptonite:block", "block": "#minecraft:buttons"},
         {"type": "kryptonite:block", "block": "#minecraft:pressure_plates"},
         {"type": "kryptonite:block", "block": "minecraft:redstone_torch"},
         {"type": "kryptonite:block", "block": "minecraft:repeater"},
         {"type": "kryptonite:block", "block": "minecraft:comparator"},
         {"type": "kryptonite:block", "block": "#minecraft:rails"}
    ]
}
```

This example will make the entity ignore redstone traps such as tripwire hooks and pressure plates.