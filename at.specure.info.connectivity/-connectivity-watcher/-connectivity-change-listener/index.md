[core](../../../index.md) / [at.specure.info.connectivity](../../index.md) / [ConnectivityWatcher](../index.md) / [ConnectivityChangeListener](./index.md)

# ConnectivityChangeListener

`interface ConnectivityChangeListener`

Callback that is used to observe connectivity changes tracked by [ConnectivityWatcher](../index.md)

### Functions

| Name | Summary |
|---|---|
| [onConnectivityChanged](on-connectivity-changed.md) | When connectivity change is detected this callback will be triggered NULL is returned if no active network is available`abstract fun onConnectivityChanged(connectivityInfo: `[`ConnectivityInfo`](../../-connectivity-info/index.md)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
