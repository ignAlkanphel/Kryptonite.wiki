ID: `kryptonite:block_state`

Checks and compares a block state property of the block. <br>
If none of the expected fields are specified, this condition will just check if the block has the specified property.

| Note |
| ---- |
| See also: See: https://minecraft.wiki/w/Block_states#List_of_block_states |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `property` | String | The name of the property that will be checked. Examples are `facing` or `age`. | true | / |
| `comparator` | `"=" "!=" "<" ">" "<=" ">="` | The comparison operator used for integer properties. | false | / |
| `compare_to` | Integer | If specified, the integer at which the integer value of the specified property will be compared to. Only used if the specified property has an integer value. | false | / |
| `value` | Boolean | If specified, the boolean to compare to the boolean value of the specified property. Only used if the specified property has a boolean value. | false | / |
| `enum` | String | If specified, the string at which the string value of the specified property will be compared to. Only used if the specified property has a string value. | false | / |

### Examples

```json
{
    "type": "kryptonite:block_state",
    "property": "lit",
    "value": true
}
```

This example will check if the block is lit like a furnace.

```json
{
    "type": "kryptonite:block_state",
    "property": "waterlogged"
}
```

This example will check if the block is water logged.

```json
{
    "type": "kryptonite:block_state",
    "property": "layers",
    "comparator": ">=",
    "compare_to": 4
}
```

This example will check if the block (like snow) has 4 or more layers.
