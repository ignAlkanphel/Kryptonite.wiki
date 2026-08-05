ID: `kryptonite:has_uuid`

Allows the player to open an instance of the Anvil GUI at their location.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `uuid` | (Dynamic) Value | The uuid to check as a string value. | true | / |

### Examples

```json
{
    "type": "kryptonite:has_uuid",
    "8667ba71-b85a-4004-af54-457a9734eed7"
}
```

This example will check if the entity's uuid is `"8667ba71-b85a-4004-af54-457a9734eed7"`