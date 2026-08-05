ID: `kryptonite:skybox`

Checks the skybox type of the dimension.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `skybox` | `"none" "overworld" "end"` | The skybox type to check. | true | / |

### Examples

```json
{
    "type": "kryptonite:skybox",
	"skybox": "none"
}
```

This example will check if the skybox of the dimension match the default Nether.