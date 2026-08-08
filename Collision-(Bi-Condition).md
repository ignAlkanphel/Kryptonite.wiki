ID: `kryptonite:collision`

Checks if the actor entity is colliding with the target entity.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `offset` | [(Dynamic) Vector3d Value](https://github.com/ignAlkanphel/Kryptonite/wiki/(Dynamic)-Vector-3d-Value-(Setting-Type)) | If specified, this offset will be applied to the actor entity's bounding box. | false | (0.0D, 0.0D, 0.0D) |

### Examples

```json
{
    "type": "kryptonite:collision",
    "offset": {
        "x": 0.5,
        "y": 0,
        "z": 0.5
    }
}
```

```json
{
    "type": "kryptonite:collision",
    "offset": {
        "x": -0.5,
        "y": 0,
        "z": -0.5
    }
}
```