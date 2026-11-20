ID: `kryptonite:consume`

Removes items from the item stack.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `amount` | Integer (Dynamic) Value (0 ~ 2147483647) | Amount of items to remove. | false | 1 |

### Examples

```json
{
    "type": "kryptonite:consume",
    "amount": 1
} 
```

This example will remove 1 item from the item stack.