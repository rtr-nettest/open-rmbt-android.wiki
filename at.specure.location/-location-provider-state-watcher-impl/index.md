[core](../../index.md) / [at.specure.location](../index.md) / [LocationProviderStateWatcherImpl](./index.md)

# LocationProviderStateWatcherImpl

`class LocationProviderStateWatcherImpl : `[`LocationProviderStateWatcher`](../-location-provider-state-watcher/index.md)

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `LocationProviderStateWatcherImpl(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [context](context.md) | `val context: `[`Context`](https://developer.android.com/reference/android/content/Context.html) |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to listen for location providing changes by system`fun addListener(listener: LocationEnabledChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [isLocationEnabled](is-location-enabled.md) | Returns true if there is location provider enabled by the system`fun isLocationEnabled(): `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [removeListener](remove-listener.md) | Remove listener from listening for changes in location providing by the system`fun removeListener(listener: LocationEnabledChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
