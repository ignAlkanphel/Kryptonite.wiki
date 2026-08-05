ID: `kryptonite:run_command`

Runs commands at the block's position.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `command` | string[] | The command(s) to run. | false | / |

### Examples

```json
{
    "type": "kryptonite:run_command",
    "command": "say Hello from a block!"
}
```

```json
{
    "type": "kryptonite:run_command",
    "command": [
        "say Command 1!",
        "say Command 2!"
    ]
}
```