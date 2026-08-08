An Object which defines an in-game key bind.

## Settings

| Setting | Type | Description | Required | Fallback |
| -------- | -------- | -------- | -------- | -------- |
| `id` | String | The (translation) key binding id, which can be seen in the lang files. | true | / |
| `continuous` | Boolean | If true, the key will be declared as needing to be held down instead of pressed once by any external field that uses it. | false | false |