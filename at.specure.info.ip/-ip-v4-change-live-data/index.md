[core](../../index.md) / [at.specure.info.ip](../index.md) / [IpV4ChangeLiveData](./index.md)

# IpV4ChangeLiveData

`class IpV4ChangeLiveData : LiveData<`[`IpInfo`](../-ip-info/index.md)`?>, OnIpV4ChangedListener`

LiveData that tracks changes of IPv4 info

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | LiveData that tracks changes of IPv4 info`IpV4ChangeLiveData(watcher: `[`IpChangeWatcher`](../-ip-change-watcher/index.md)`)` |

### Functions

| Name | Summary |
|---|---|
| [onActive](on-active.md) | `fun onActive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onInactive](on-inactive.md) | `fun onInactive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onIpV4Changed](on-ip-v4-changed.md) | Method will be called after IPv4 change was detected`fun onIpV4Changed(info: `[`IpInfo`](../-ip-info/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
