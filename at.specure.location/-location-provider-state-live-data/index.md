[core](../../index.md) / [at.specure.location](../index.md) / [LocationProviderStateLiveData](./index.md)

# LocationProviderStateLiveData

`class LocationProviderStateLiveData : LiveData<`[`LocationProviderState`](../-location-provider-state/index.md)`>, LocationEnabledChangeListener, LocationAccessChangeListener`

LiveData that observes enabled/disabled states of location providers(gps/network)

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | LiveData that observes enabled/disabled states of location providers(gps/network)`LocationProviderStateLiveData(locationState: `[`LocationProviderStateWatcher`](../-location-provider-state-watcher/index.md)`, locationAccess: `[`LocationAccess`](../../at.specure.util.permission/-location-access/index.md)`)` |

### Functions

| Name | Summary |
|---|---|
| [onActive](on-active.md) | `fun onActive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onInactive](on-inactive.md) | `fun onInactive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onLocationAccessChanged](on-location-access-changed.md) | Will be triggered when location permission was changed`fun onLocationAccessChanged(isAllowed: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onLocationStateChange](on-location-state-change.md) | Triggered when user turn on or off location access in the device settings`fun onLocationStateChange(enabled: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
