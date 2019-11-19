[core](../../index.md) / [at.specure.util.permission](../index.md) / [PhoneStateAccessImpl](./index.md)

# PhoneStateAccessImpl

`class PhoneStateAccessImpl : `[`PhoneStateAccess`](../-phone-state-access/index.md)

Implementation of [PhoneStateAccess](../-phone-state-access/index.md) that
checks [android.Manifest.permission.READ_PHONE_STATE](https://developer.android.com/reference/android/Manifest/permission.html#READ_PHONE_STATE) granted

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Implementation of [PhoneStateAccess](../-phone-state-access/index.md) that checks [android.Manifest.permission.READ_PHONE_STATE](https://developer.android.com/reference/android/Manifest/permission.html#READ_PHONE_STATE) granted`PhoneStateAccessImpl(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [isAllowed](is-allowed.md) | Is permission allowed`val isAllowed: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [requiredPermission](required-permission.md) | Permission from android.Manifest.permission.* to request`val requiredPermission: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to handle phone state permission changes`fun addListener(listener: PhoneStateAccessChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [notifyPermissionsUpdated](notify-permissions-updated.md) | Notify that permission was updated`fun notifyPermissionsUpdated(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from handling phone state permission changes`fun removeListener(listener: PhoneStateAccessChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
