ID: `kryptonite:consume`

Removes the specified amount of items from the item stack.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `amount` | (Dynamic) Value | Amount of items to remove. | false | 1 |

### Examples

```json
{
    "type": "kryptonite:consume",
    "amount": 1
} 
```

This example will remove 1 item from the item stack.