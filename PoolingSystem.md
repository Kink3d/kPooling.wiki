#### BACK > [Scripting API](https://github.com/Kink3d/kPooling/wiki/Scripting-API)
---

The main static class for kPooling. This class defines all the API required for creating and managing pools, as well as getting and returning instances.

## Public Methods

### HasPool<T>
_return bool_

Tests for existing Pool of type T with given key.

| Argument        | Type    | Description                                                    |
|-----------------|---------|----------------------------------------------------------------|
| key             | object  | Unique identifier for Pool.                                    |

### CreatePool<T>
_return void_

Creates a new Pool of type T.

| Argument        | Type    | Description                                                    |
|-----------------|---------|----------------------------------------------------------------|
| key             | object  | Unique identifier for Pool.                                    |
| source          | T       | The object to base instances from.                             |
| instanceCount   | int     | Amount of instances to create.                                 |

### DestroyPool<T>
_return void_

Destroys existing Pool of type T with given key.

| Argument        | Type    | Description                                                    |
|-----------------|---------|----------------------------------------------------------------|
| key             | object  | Unique identifier for Pool.                                    |

### TryGetInstance<T>
_return bool_

Tries to get an Instance of type T from Pool with given key.

| Argument        | Type    | Description                                                    |
|-----------------|---------|----------------------------------------------------------------|
| key             | object  | Unique identifier for Pool.                                    |
| source          | out T   | Returned instance.                                             |

### ReturnInstance<T>
_return void_

Returns an Instance of type T to Pool with given key.

| Argument        | Type    | Description                                                    |
|-----------------|---------|----------------------------------------------------------------|
| key             | object  | Unique identifier for Pool.                                    |
| source          | T       | Instance to return.                                            |