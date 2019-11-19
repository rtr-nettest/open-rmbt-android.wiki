[core](../../index.md) / [at.specure.location](../index.md) / [LocationProviderStateWatcher](./index.md)

# LocationProviderStateWatcher

`interface LocationProviderStateWatcher`

### Types

| Name | Summary |
|---|---|
| [LocationEnabledChangeListener](-location-enabled-change-listener/index.md) | Interface to listen on changes in providing geolocation information from system`interface LocationEnabledChangeListener` |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to listen for location providing changes by system`abstract fun addListener(listener: LocationEnabledChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [isLocationEnabled](is-location-enabled.md) | Returns true if there is location provider enabled by the system`abstract fun isLocationEnabled(): `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [removeListener](remove-listener.md) | Remove listener from listening for changes in location providing by the system`abstract fun removeListener(listener: LocationEnabledChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Inheritors

| Name | Summary |
|---|---|
| [LocationProviderStateWatcherImpl](../-location-provider-state-watcher-impl/index.md) | `class LocationProviderStateWatcherImpl : `[`LocationProviderStateWatcher`](./index.md) |
