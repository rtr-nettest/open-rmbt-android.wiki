[core](../../index.md) / [at.specure.location](../index.md) / [LocationInfoLiveData](./index.md)

# LocationInfoLiveData

`class LocationInfoLiveData : LiveData<`[`LocationInfo`](../-location-info/index.md)`>, LocationInfoChangeListener`

LiveData that observes location changes

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | LiveData that observes location changes`LocationInfoLiveData(locationInfo: `[`LocationWatcher`](../-location-watcher/index.md)`)` |

### Functions

| Name | Summary |
|---|---|
| [onActive](on-active.md) | `fun onActive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onInactive](on-inactive.md) | `fun onInactive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onLocationInfoChanged](on-location-info-changed.md) | Triggered whenever location info is changed`fun onLocationInfoChanged(locationInfo: `[`LocationInfo`](../-location-info/index.md)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
