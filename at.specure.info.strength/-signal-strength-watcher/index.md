[core](../../index.md) / [at.specure.info.strength](../index.md) / [SignalStrengthWatcher](./index.md)

# SignalStrengthWatcher

`interface SignalStrengthWatcher`

Watcher that is responsible for tracking signal strength of active network

### Types

| Name | Summary |
|---|---|
| [SignalStrengthListener](-signal-strength-listener/index.md) | Callback that is used by [SignalStrengthWatcher](./index.md) to receive [SignalStrengthInfo](../-signal-strength-info/index.md) updates of currently active network`interface SignalStrengthListener` |

### Properties

| Name | Summary |
|---|---|
| [lastSignalStrength](last-signal-strength.md) | The last received signal strength`abstract val lastSignalStrength: `[`SignalStrengthInfo`](../-signal-strength-info/index.md)`?` |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to start receiving updates of [SignalStrengthInfo](../-signal-strength-info/index.md)`abstract fun addListener(listener: SignalStrengthListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from receiving signal strength updates`abstract fun removeListener(listener: SignalStrengthListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Inheritors

| Name | Summary |
|---|---|
| [SignalStrengthWatcherImpl](../-signal-strength-watcher-impl/index.md) | Basic implementation of [SignalStrengthInfo](../-signal-strength-info/index.md) that using [ActiveNetworkWatcher](../../at.specure.info.network/-active-network-watcher/index.md) and [WifiInfoWatcher](../../at.specure.info.wifi/-wifi-info-watcher/index.md) to detect network changes and handle signal strength changes of current network available on the mobile device`class SignalStrengthWatcherImpl : `[`SignalStrengthWatcher`](./index.md) |
