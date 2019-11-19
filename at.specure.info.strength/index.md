[core](../index.md) / [at.specure.info.strength](./index.md)

## Package at.specure.info.strength

### Types

| Name | Summary |
|---|---|
| [SignalStrengthInfo](-signal-strength-info/index.md) | Class that contains data about signal strength`data class SignalStrengthInfo` |
| [SignalStrengthLiveData](-signal-strength-live-data/index.md) | LiveData that observes cellular signal strength changes`class SignalStrengthLiveData : LiveData<`[`SignalStrengthInfo`](-signal-strength-info/index.md)`?>, SignalStrengthListener` |
| [SignalStrengthWatcher](-signal-strength-watcher/index.md) | Watcher that is responsible for tracking signal strength of active network`interface SignalStrengthWatcher` |
| [SignalStrengthWatcherImpl](-signal-strength-watcher-impl/index.md) | Basic implementation of [SignalStrengthInfo](-signal-strength-info/index.md) that using [ActiveNetworkWatcher](../at.specure.info.network/-active-network-watcher/index.md) and [WifiInfoWatcher](../at.specure.info.wifi/-wifi-info-watcher/index.md) to detect network changes and handle signal strength changes of current network available on the mobile device`class SignalStrengthWatcherImpl : `[`SignalStrengthWatcher`](-signal-strength-watcher/index.md) |
