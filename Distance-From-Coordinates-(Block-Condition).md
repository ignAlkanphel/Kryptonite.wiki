ID: `kryptonite:distance_from_coordinates`

Checks and compares the distance of the block's current position to the specified coordinates.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `reference` | `"world_spawn" "world_origin"` | The point to compare the distance to. | false | WORLD_ORIGIN |
| `shape` | [Shape](https://github.com/ignAlkanphel/Kryptonite/wiki/Shape-(Setting-Type)) | Determines the shape of the check. | false | CUBE |
| `round_to_digit` | Integer | Rounds the result to the closest number with the specified amount of digits after the comma. Negative numbers also work (e.g: -2 rounds to multiples of 100). | false | / |
| `offset` | Vector3d | Determines how much the reference point should be offset. | false | / |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Determines how the calculated distance (in blocks) should be compared to the specified value. | true | / |
| `compare_to` | Double | The value at which the calculated distance (in blocks) will be compared to. | true | / |
| `scale_reference_to_dimension` | Boolean | Whether to scale the reference coordinates to the current dimension. | false | true |
| `scale_distance_to_dimension` | Boolean | Whether to scale the calculated distance to the current dimension. | false | false |
| `ignore_x` | Boolean | If to consider the X axis to be 0. | false | false |
| `ignore_y` | Boolean | If to consider the Y axis to be 0. | false | false |
| `ignore_z` | Boolean | If to consider the Z axis to be 0. | false | false |

### Examples

```json
"block_conditions": {
    "type": "kryptonite:distance_from_coordinates",
    "offset": {
        "x": 1024,
        "z": 512
    },
    "ignore_y": true,
    "comparator": "<",
    "compare_to": 8
}
```

This example will check if the block is within an 8 blocks radius relative to the specified coordinates (X: 1024, Z: 512).