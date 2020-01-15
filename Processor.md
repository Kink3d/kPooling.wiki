#### BACK > [Scripting API](https://github.com/Kink3d/kPooling/wiki/Scripting-API)
---

API for defining behaviour of pooling with custom C# types. See [Getting started](https://github.com/Kink3d/kPooling/wiki/Getting-Started) for more information.

All custom `Processor` classes must inherit from `Processor<T>` where `T` is the type of object you wish to add pooling support for. See the built-in class `GameObjectProcessor` for an example.

## Public Methods

### CreateInstance
_return T_

Create new Instance of Type T using source object.

| Argument        | Type    | Description                                                    |
|-----------------|---------|----------------------------------------------------------------|
| key             | object  | Unique identifier for Pool.                                    |
| source          | T       | Source object.                                                 |

### DestroyInstance
_return void_

Destroy Instance of Type T.

| Argument        | Type    | Description                                                    |
|-----------------|---------|----------------------------------------------------------------|
| key             | object  | Unique identifier for Pool.                                    |
| instance        | T       | Instance to destroy.                                           |

### OnEnableInstance
_return void_

Called when instance is enabled.

| Argument        | Type    | Description                                                    |
|-----------------|---------|----------------------------------------------------------------|
| key             | object  | Unique identifier for Pool.                                    |
| instance        | T       | Instance to enable.                                            |

### OnDisableInstance
_return void_

Called when instance is disabled.

| Argument        | Type    | Description                                                    |
|-----------------|---------|----------------------------------------------------------------|
| key             | object  | Unique identifier for Pool.                                    |
| instance        | T       | Instance to disable.                                           |