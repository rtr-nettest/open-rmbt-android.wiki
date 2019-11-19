[core](../../index.md) / [at.specure.util.permission](../index.md) / [LocationAccessImpl](./index.md)

# LocationAccessImpl

`class LocationAccessImpl : `[`LocationAccess`](../-location-access/index.md)

Implementation of [LocationAccess](../-location-access/index.md) that
checks [android.Manifest.permission.ACCESS_FINE_LOCATION](https://developer.android.com/reference/android/Manifest/permission.html#ACCESS_FINE_LOCATION) granted

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Implementation of [LocationAccess](../-location-access/index.md) that checks [android.Manifest.permission.ACCESS_FINE_LOCATION](https://developer.android.com/reference/android/Manifest/permission.html#ACCESS_FINE_LOCATION) granted`LocationAccessImpl(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [isAllowed](is-allowed.md) | Is permission allowed`val isAllowed: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [requiredPermission](required-permission.md) | Permission from android.Manifest.permission.* to request`val requiredPermission: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to handle location permission changes`fun addListener(listener: LocationAccessChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [notifyPermissionsUpdated](notify-permissions-updated.md) | Notify that permission was updated`fun notifyPermissionsUpdated(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from handling location permission changes`fun removeListener(listener: LocationAccessChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
