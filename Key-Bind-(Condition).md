ID: `kryptonite:key_bind`

Checks if the player is pressing the specified keybinding.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `key` | [Key Bind](https://github.com/ignAlkanphel/Kryptonite/wiki/Key-Bind-(Setting-Type)) | The keybinding to check. | true | / |

```json
{
    "type": "kryptonite:key_bind",
    "key": {
        "id": "key.forward",
        "continuous": false
    }
}
```

This example will check if the player pressed the `key.forward` keybinding.

```json
{
    "type": "kryptonite:key_bind",
    "key": {
        "id": "key.forward",
        "continuous": true
    }
}
```

This example will check if the player is holding down the `key.forward` keybinding.