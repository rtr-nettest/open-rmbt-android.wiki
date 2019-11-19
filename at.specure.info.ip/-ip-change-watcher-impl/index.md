[core](../../index.md) / [at.specure.info.ip](../index.md) / [IpChangeWatcherImpl](./index.md)

# IpChangeWatcherImpl

`class IpChangeWatcherImpl : `[`IpChangeWatcher`](../-ip-change-watcher/index.md)`, ConnectivityChangeListener`

Basic implementation of [IpChangeWatcher](../-ip-change-watcher/index.md) that uses [ConnectivityWatcher](../../at.specure.info.connectivity/-connectivity-watcher/index.md) to detect network changes

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Basic implementation of [IpChangeWatcher](../-ip-change-watcher/index.md) that uses [ConnectivityWatcher](../../at.specure.info.connectivity/-connectivity-watcher/index.md) to detect network changes`IpChangeWatcherImpl(controlServerClient: <ERROR CLASS>, connectivityWatcher: `[`ConnectivityWatcher`](../../at.specure.info.connectivity/-connectivity-watcher/index.md)`)` |

### Properties

| Name | Summary |
|---|---|
| [lastIPv4Address](last-i-pv4-address.md) | The latest IPv4 available for current active network`val lastIPv4Address: `[`IpInfo`](../-ip-info/index.md) |
| [lastIPv6Address](last-i-pv6-address.md) | The latest IPv6 available for current active network`val lastIPv6Address: `[`IpInfo`](../-ip-info/index.md) |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener for IPv4 address changes`fun addListener(listener: OnIpV4ChangedListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>Add listener for IPv6 address changes`fun addListener(listener: OnIpV6ChangedListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onConnectivityChanged](on-connectivity-changed.md) | When connectivity change is detected this callback will be triggered NULL is returned if no active network is available`fun onConnectivityChanged(connectivityInfo: `[`ConnectivityInfo`](../../at.specure.info.connectivity/-connectivity-info/index.md)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from IPv4 address change tracking`fun removeListener(listener: OnIpV4ChangedListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>Remove listener from IPv6 address change tracking`fun removeListener(listener: OnIpV6ChangedListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [updateIpV4](update-ip-v4.md) | Request an IPv4 address update`fun updateIpV4(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [updateIpV6](update-ip-v6.md) | Request an IPv6 address update`fun updateIpV6(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
