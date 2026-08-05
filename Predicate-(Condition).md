ID: `kryptonite:predicate`

Checks if the entity fulfills a specified predicate. <br>
Warning that it operates on the server-side.

| Note |
| ---- |
| See also: https://minecraft.wiki/w/Predicate |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `predicate` | Identifier | The namespace and id of the predicate to test. | true | / |

### Examples

```json
{
    "type": "kryptonite:predicate",
    "predicate": "namespace:predicate_id"
}
```