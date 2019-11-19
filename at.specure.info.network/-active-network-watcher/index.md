[core](../../index.md) / [at.specure.info.network](../index.md) / [ActiveNetworkWatcher](./index.md)

# ActiveNetworkWatcher

`class ActiveNetworkWatcher`

Active network watcher that is aggregates all network watchers
to detect which one is currently active and get its data

### Types

| Name | Summary |
|---|---|
| [NetworkChangeListener](-network-change-listener/index.md) | Callback that is used to observe active network change tracked by [ActiveNetworkWatcher](./index.md)`interface NetworkChangeListener` |

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Active network watcher that is aggregates all network watchers to detect which one is currently active and get its data`ActiveNetworkWatcher(connectivityWatcher: `[`ConnectivityWatcher`](../../at.specure.info.connectivity/-connectivity-watcher/index.md)`, wifiInfoWatcher: `[`WifiInfoWatcher`](../../at.specure.info.wifi/-wifi-info-watcher/index.md)`, cellInfoWatcher: `[`CellInfoWatcher`](../../at.specure.info.cell/-cell-info-watcher/index.md)`)` |

### Properties

| Name | Summary |
|---|---|
| [currentNetworkInfo](current-network-info.md) | Returns active network information [NetworkInfo](../-network-info/index.md) if it is available`val currentNetworkInfo: `[`NetworkInfo`](../-network-info/index.md)`?` |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add callback to start receiving active network changes`fun addListener(listener: NetworkChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove callback from receiving updates of active network changes`fun removeListener(listener: NetworkChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
