ID: `kryptonite:uuid`

Checks if the entity has the specified UUID.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `uuid` | String / Value | The uuid to check as a string value. | true | / |

### Examples

```json
{
    "type": "kryptonite:uuid",
    "8667ba71-b85a-4004-af54-457a9734eed7"
}
```

This example will check if the entity's uuid is `8667ba71-b85a-4004-af54-457a9734eed7`