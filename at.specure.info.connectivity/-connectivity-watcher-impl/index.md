[core](../../index.md) / [at.specure.info.connectivity](../index.md) / [ConnectivityWatcherImpl](./index.md)

# ConnectivityWatcherImpl

`class ConnectivityWatcherImpl : `[`ConnectivityWatcher`](../-connectivity-watcher/index.md)

Basic implementation of [ConnectivityWatcher](../-connectivity-watcher/index.md) to track connectivity changes using [android.net.ConnectivityManager](https://developer.android.com/reference/android/net/ConnectivityManager.html)

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Basic implementation of [ConnectivityWatcher](../-connectivity-watcher/index.md) to track connectivity changes using [android.net.ConnectivityManager](https://developer.android.com/reference/android/net/ConnectivityManager.html)`ConnectivityWatcherImpl(connectivityManager: `[`ConnectivityManager`](https://developer.android.com/reference/android/net/ConnectivityManager.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [activeNetwork](active-network.md) | active network information if there is no active network, null will be returned`val activeNetwork: `[`ConnectivityInfo`](../-connectivity-info/index.md)`?` |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to observe connectivity changes`fun addListener(listener: ConnectivityChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from observing connectivity changes`fun removeListener(listener: ConnectivityChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
