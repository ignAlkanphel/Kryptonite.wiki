An Object of value-driven color channels that support an alpha channel.

| Note |
| ---- |
| See also: https://docs-preview.threetag.net/docs/logic/values |

## Settings

| Setting | Type | Description | Required | Fallback |
| -------- | -------- | -------- | -------- | -------- |
| `red` | `Value` | The value used for the red channel. | false | `1.0` |
| `green` | `Value` | The value used for the green channel. | false | `1.0` |
| `blue` | `Value` | The value used for the blue channel. | false | `1.0` |
| `alpha` | `Value` | The value used for the alpha channel. | false | `1.0` |

## Examples

### A static value for the `red` channel.

```json
{
  "red": 1.0,
  "green": 0.0,
  "blue": 0.0,
  "alpha": 1.0
}
```

### A dynamic value for the `red` channel using a [data attachment](https://docs-preview.threetag.net/docs/advanced/data-attachments).

```json
{
  "red": {
    "type": "palladium:float_data_attachment",
    "attachment": "namespace:attachmnet_id",
    "fallback": 0.0
  },
  "green": 0.0,
  "blue": 0.0,
  "alpha": 1.0
}
```