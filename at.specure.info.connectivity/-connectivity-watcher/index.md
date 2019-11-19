[core](../../index.md) / [at.specure.info.connectivity](../index.md) / [ConnectivityWatcher](./index.md)

# ConnectivityWatcher

`interface ConnectivityWatcher`

Watcher that is responsible for tracking active network state

### Types

| Name | Summary |
|---|---|
| [ConnectivityChangeListener](-connectivity-change-listener/index.md) | Callback that is used to observe connectivity changes tracked by [ConnectivityWatcher](./index.md)`interface ConnectivityChangeListener` |

### Properties

| Name | Summary |
|---|---|
| [activeNetwork](active-network.md) | active network information if there is no active network, null will be returned`abstract val activeNetwork: `[`ConnectivityInfo`](../-connectivity-info/index.md)`?` |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to observe connectivity changes`abstract fun addListener(listener: ConnectivityChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from observing connectivity changes`abstract fun removeListener(listener: ConnectivityChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Inheritors

| Name | Summary |
|---|---|
| [ConnectivityWatcherImpl](../-connectivity-watcher-impl/index.md) | Basic implementation of [ConnectivityWatcher](./index.md) to track connectivity changes using [android.net.ConnectivityManager](https://developer.android.com/reference/android/net/ConnectivityManager.html)`class ConnectivityWatcherImpl : `[`ConnectivityWatcher`](./index.md) |
