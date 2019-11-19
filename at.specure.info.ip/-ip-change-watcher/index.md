[core](../../index.md) / [at.specure.info.ip](../index.md) / [IpChangeWatcher](./index.md)

# IpChangeWatcher

`interface IpChangeWatcher`

Ip change watcher that tracks changes of IPv4 and IPv6 address changes for an active network

### Types

| Name | Summary |
|---|---|
| [OnIpV4ChangedListener](-on-ip-v4-changed-listener/index.md) | Listener to track IPv4 changes`interface OnIpV4ChangedListener` |
| [OnIpV6ChangedListener](-on-ip-v6-changed-listener/index.md) | Listener to track IPv6 changes`interface OnIpV6ChangedListener` |

### Properties

| Name | Summary |
|---|---|
| [lastIPv4Address](last-i-pv4-address.md) | The latest IPv4 available for current active network`abstract val lastIPv4Address: `[`IpInfo`](../-ip-info/index.md) |
| [lastIPv6Address](last-i-pv6-address.md) | The latest IPv6 available for current active network`abstract val lastIPv6Address: `[`IpInfo`](../-ip-info/index.md) |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener for IPv4 address changes`abstract fun addListener(listener: OnIpV4ChangedListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>Add listener for IPv6 address changes`abstract fun addListener(listener: OnIpV6ChangedListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from IPv4 address change tracking`abstract fun removeListener(listener: OnIpV4ChangedListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>Remove listener from IPv6 address change tracking`abstract fun removeListener(listener: OnIpV6ChangedListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [updateIpV4](update-ip-v4.md) | Request an IPv4 address update`abstract fun updateIpV4(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [updateIpV6](update-ip-v6.md) | Request an IPv6 address update`abstract fun updateIpV6(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Inheritors

| Name | Summary |
|---|---|
| [IpChangeWatcherImpl](../-ip-change-watcher-impl/index.md) | Basic implementation of [IpChangeWatcher](./index.md) that uses [ConnectivityWatcher](../../at.specure.info.connectivity/-connectivity-watcher/index.md) to detect network changes`class IpChangeWatcherImpl : `[`IpChangeWatcher`](./index.md)`, ConnectivityChangeListener` |
