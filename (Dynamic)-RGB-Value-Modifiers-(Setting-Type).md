A `Value`-driven color that supports an alpha channel.

All are optional, and any omitted will default to `1.0` (white).

| Note |
| ---- |
| See also: https://docs-preview.threetag.net/docs/logic/values |

## Settings

| Setting | Type | Default | Description |
| -------- | -------- | -------- | ----------- |
| `red` | `Value` | `1.0` | The value used for the red channel. |
| `green` | `Value` | `1.0` | The value used for the green channel. |
| `blue` | `Value` | `1.0` | The value used for the blue channel. |
| `alpha` | `Value` | `1.0` | The value used for the alpha channel. |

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
  "blue": 0.0
}
```