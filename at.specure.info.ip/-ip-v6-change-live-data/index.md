[core](../../index.md) / [at.specure.info.ip](../index.md) / [IpV6ChangeLiveData](./index.md)

# IpV6ChangeLiveData

`class IpV6ChangeLiveData : LiveData<`[`IpInfo`](../-ip-info/index.md)`?>, OnIpV6ChangedListener`

LiveData that tracks changes of IPv6 info

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | LiveData that tracks changes of IPv6 info`IpV6ChangeLiveData(watcher: `[`IpChangeWatcher`](../-ip-change-watcher/index.md)`)` |

### Functions

| Name | Summary |
|---|---|
| [onActive](on-active.md) | `fun onActive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onInactive](on-inactive.md) | `fun onInactive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onIpV6Changed](on-ip-v6-changed.md) | Method will be called after IPv6 change was detected`fun onIpV6Changed(info: `[`IpInfo`](../-ip-info/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
