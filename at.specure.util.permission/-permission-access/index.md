[core](../../index.md) / [at.specure.util.permission](../index.md) / [PermissionAccess](./index.md)

# PermissionAccess

`interface PermissionAccess`

Basic interface for handle Android runtime permissions

### Properties

| Name | Summary |
|---|---|
| [isAllowed](is-allowed.md) | Is permission allowed`abstract val isAllowed: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [requiredPermission](required-permission.md) | Permission from android.Manifest.permission.* to request`abstract val requiredPermission: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

### Functions

| Name | Summary |
|---|---|
| [notifyPermissionsUpdated](notify-permissions-updated.md) | Notify that permission was updated`abstract fun notifyPermissionsUpdated(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Inheritors

| Name | Summary |
|---|---|
| [LocationAccess](../-location-access/index.md) | Checks location permission is permitted`interface LocationAccess : `[`PermissionAccess`](./index.md) |
| [PhoneStateAccess](../-phone-state-access/index.md) | Checks phone state permission is permitted`interface PhoneStateAccess : `[`PermissionAccess`](./index.md) |
