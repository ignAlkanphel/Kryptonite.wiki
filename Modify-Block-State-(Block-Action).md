ID: `kryptonite:modify_block_state`

Modifies the block state property of the block. Depending on the property type, different values are expected: boolean properties use `value`, enumeration properties use `enum`, and integer properties use `operation` and `change`.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `property` | String | The name of the block state property to modify. | true | / |
| `operation` | `"add", "set"` | Determines how the value specified in the `"change"` field is operated on the specified property. | false | ADD |
| `change` | Integer | If specified, the value to add, remove or set to/from the specified property if the specified property is an integer. | false | / |
| `value` | Boolean | If specified, the boolean to use as the new value for the specified property if the specified property is a boolean. | false | / |
| `enum` | String | If specified, the string to use as the new value for the specified property if the specified property is a string. | false | / |
| `cycle` | Boolean | If true, changes the property to the next state in the cycle, ignoring all other optional fields. All property types can use this operation. | false | false |

### Examples

```json
{
    "type": "kryptonite:modify_block_state",
    "property": "facing",
    "cycle": true
}
```

This example will cycle through the values of the facing property if available.