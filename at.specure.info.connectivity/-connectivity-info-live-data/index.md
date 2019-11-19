[core](../../index.md) / [at.specure.info.connectivity](../index.md) / [ConnectivityInfoLiveData](./index.md)

# ConnectivityInfoLiveData

`class ConnectivityInfoLiveData : LiveData<`[`ConnectivityInfo`](../-connectivity-info/index.md)`?>, ConnectivityChangeListener`

LiveData that observes changes of [ConnectivityInfo](../-connectivity-info/index.md) from [ConnectivityWatcher](../-connectivity-watcher/index.md)
If no active connection is available null well be posted

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | LiveData that observes changes of [ConnectivityInfo](../-connectivity-info/index.md) from [ConnectivityWatcher](../-connectivity-watcher/index.md) If no active connection is available null well be posted`ConnectivityInfoLiveData(connectivityWatcher: `[`ConnectivityWatcher`](../-connectivity-watcher/index.md)`)` |

### Functions

| Name | Summary |
|---|---|
| [onActive](on-active.md) | `fun onActive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onConnectivityChanged](on-connectivity-changed.md) | When connectivity change is detected this callback will be triggered NULL is returned if no active network is available`fun onConnectivityChanged(connectivityInfo: `[`ConnectivityInfo`](../-connectivity-info/index.md)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onInactive](on-inactive.md) | `fun onInactive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
