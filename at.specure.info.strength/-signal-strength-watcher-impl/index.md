[core](../../index.md) / [at.specure.info.strength](../index.md) / [SignalStrengthWatcherImpl](./index.md)

# SignalStrengthWatcherImpl

`class SignalStrengthWatcherImpl : `[`SignalStrengthWatcher`](../-signal-strength-watcher/index.md)

Basic implementation of [SignalStrengthInfo](../-signal-strength-info/index.md) that using [ActiveNetworkWatcher](../../at.specure.info.network/-active-network-watcher/index.md) and [WifiInfoWatcher](../../at.specure.info.wifi/-wifi-info-watcher/index.md) to detect network changes and handle
signal strength changes of current network available on the mobile device

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Basic implementation of [SignalStrengthInfo](../-signal-strength-info/index.md) that using [ActiveNetworkWatcher](../../at.specure.info.network/-active-network-watcher/index.md) and [WifiInfoWatcher](../../at.specure.info.wifi/-wifi-info-watcher/index.md) to detect network changes and handle signal strength changes of current network available on the mobile device`SignalStrengthWatcherImpl(telephonyManager: `[`TelephonyManager`](https://developer.android.com/reference/android/telephony/TelephonyManager.html)`, activeNetworkWatcher: `[`ActiveNetworkWatcher`](../../at.specure.info.network/-active-network-watcher/index.md)`, wifiInfoWatcher: `[`WifiInfoWatcher`](../../at.specure.info.wifi/-wifi-info-watcher/index.md)`)` |

### Properties

| Name | Summary |
|---|---|
| [lastSignalStrength](last-signal-strength.md) | The last received signal strength`val lastSignalStrength: `[`SignalStrengthInfo`](../-signal-strength-info/index.md)`?` |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to start receiving updates of [SignalStrengthInfo](../-signal-strength-info/index.md)`fun addListener(listener: SignalStrengthListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from receiving signal strength updates`fun removeListener(listener: SignalStrengthListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
