An Object used to modify a value using a specified operation.

## Settings

| Setting | Type | Description | Required | Fallback |
| ------- | ---- | ----------- | -------- | -------- |
| `amount` | [`Value`](https://docs-preview.threetag.net/docs/logic/values) | The value used by the modifier. | true | / |
| `operation` | [`Operation`](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifier-Operation-(Setting-Type)) | The operation used to modify the value. | true | / |

## Examples

### A modifier whose amount uses a static value for the `amount`.

```json
{
  "amount": 10,
  "operation": "add_base_early"
}
```

### A modifier that uses a dynamic value for the `amount`.

```json
{
  "amount": {
    "type": "palladium:float_data_attachment",
    "attachment": "namespace:attachmnet_id",
    "fallback": 0.0
  },
  "operation": "multiply_base_additive"
}