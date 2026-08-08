ID: `kryptonite:enchantment`

Checks and compares the enchantment level of an item.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `enchantment` | Enchantment | The enchantment to check. If omitted, checks any enchantment. | false | / |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | The fuel time value (in ticks) of the item stack should be compared to the value. | true | / |
| `compare_to` | (Dynamic) Value | The value at which the fuel time value (in ticks) of the item stack will be compared to. | true | / |

### Examples

```json
{
    "type": "kryptonite:enchantment",
    "comparator": "=",
    "compare_to": 2
}
```

This example will check if the item is enchanted with any enchant with a level of 2.

```json
{
    "type": "kryptonite:enchantment",
    "enchantment": "minecraft:efficiency",
    "comparator": ">=",
    "compare_to": 5
}
```

This example will check if the item has the `minecraft:efficiency' enchant with a level of 5 or greater.