ID: `kryptonite:fuel`

Checks and compares the value of items considered as fuel.

| Note |
| ---- |
| See also: See: https://minecraft.wiki/w/Smelting#Fuel |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | The fuel time value (in ticks) of the item stack should be compared to the value. | false | GREATER_THAN |
| `compare_to` | Integer (Dynamic) Value (0 ~ 2147483647) | The value at which the fuel time value (in ticks) of the item stack will be compared to. | true | / |

### Examples

```json
{
    "type": "kryptonite:fuel",
    "comparator": ">=",
    "compare_to": 10
}
```

This example will check if the item fuel time value of 10 or more.