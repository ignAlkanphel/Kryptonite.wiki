ID: `kryptonite:damage`

Damages the item stack.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `amount` | Integer (Dynamic) Value (0 ~ 2147483647) | Amount of damage to apply to the item stack. | false | 1 |
| `ignore_unbreaking` | Boolean / Value | If true, it will ignore the `minecraft:unbreaking` enchantment. | false | false |

### Examples

```json
{
    "type": "kryptonite:damage",
    "amount": 10,
    "ignore_unbreaking": true
} 
```

This example will damage the item stack by 10, ignoring the `minecraft:unbreaking` enchantment.
