ID: `kryptonite:command_result`

Compares the result of the specified command to the specified value at the position of the block. <br>

| Note |
| ---- |
| This operates server-side. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `command` | String | The commands to run. | true | / |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | Integer | Value that is being compared against | true | / |

### Examples

```json
{
    "type": "kryptonite:command_result",
    "command": "execute align xyz if entity @e[dy=0,dx=0,dz=0]",
    "comparator": ">=",
    "compare_to": 1
}
```