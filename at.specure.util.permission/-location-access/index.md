[core](../../index.md) / [at.specure.util.permission](../index.md) / [LocationAccess](./index.md)

# LocationAccess

`interface LocationAccess : `[`PermissionAccess`](../-permission-access/index.md)

Checks location permission is permitted

### Types

| Name | Summary |
|---|---|
| [LocationAccessChangeListener](-location-access-change-listener/index.md) | Listener to receive permission updates from [LocationAccess](./index.md)`interface LocationAccessChangeListener` |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to handle location permission changes`abstract fun addListener(listener: LocationAccessChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from handling location permission changes`abstract fun removeListener(listener: LocationAccessChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Inheritors

| Name | Summary |
|---|---|
| [LocationAccessImpl](../-location-access-impl/index.md) | Implementation of [LocationAccess](./index.md) that checks [android.Manifest.permission.ACCESS_FINE_LOCATION](https://developer.android.com/reference/android/Manifest/permission.html#ACCESS_FINE_LOCATION) granted`class LocationAccessImpl : `[`LocationAccess`](./index.md) |
