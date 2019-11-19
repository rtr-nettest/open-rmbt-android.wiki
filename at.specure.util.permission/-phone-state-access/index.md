[core](../../index.md) / [at.specure.util.permission](../index.md) / [PhoneStateAccess](./index.md)

# PhoneStateAccess

`interface PhoneStateAccess : `[`PermissionAccess`](../-permission-access/index.md)

Checks phone state permission is permitted

### Types

| Name | Summary |
|---|---|
| [PhoneStateAccessChangeListener](-phone-state-access-change-listener/index.md) | Listener to receive permission updates from [PhoneStateAccess](./index.md)`interface PhoneStateAccessChangeListener` |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to handle phone state permission changes`abstract fun addListener(listener: PhoneStateAccessChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from handling phone state permission changes`abstract fun removeListener(listener: PhoneStateAccessChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Inheritors

| Name | Summary |
|---|---|
| [PhoneStateAccessImpl](../-phone-state-access-impl/index.md) | Implementation of [PhoneStateAccess](./index.md) that checks [android.Manifest.permission.READ_PHONE_STATE](https://developer.android.com/reference/android/Manifest/permission.html#READ_PHONE_STATE) granted`class PhoneStateAccessImpl : `[`PhoneStateAccess`](./index.md) |
