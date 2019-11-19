[core](../../index.md) / [at.specure.info.network](../index.md) / [ActiveNetworkLiveData](./index.md)

# ActiveNetworkLiveData

`class ActiveNetworkLiveData : LiveData<`[`NetworkInfo`](../-network-info/index.md)`?>, NetworkChangeListener`

LiveData that observes changes of active network from [ActiveNetworkWatcher](../-active-network-watcher/index.md)
If no active connection is available null well be posted

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | LiveData that observes changes of active network from [ActiveNetworkWatcher](../-active-network-watcher/index.md) If no active connection is available null well be posted`ActiveNetworkLiveData(activeNetworkWatcher: `[`ActiveNetworkWatcher`](../-active-network-watcher/index.md)`)` |

### Functions

| Name | Summary |
|---|---|
| [onActive](on-active.md) | `fun onActive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onActiveNetworkChanged](on-active-network-changed.md) | When active network change is detected this callback will be triggered if no active network is available null will be returned`fun onActiveNetworkChanged(info: `[`NetworkInfo`](../-network-info/index.md)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onInactive](on-inactive.md) | `fun onInactive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
