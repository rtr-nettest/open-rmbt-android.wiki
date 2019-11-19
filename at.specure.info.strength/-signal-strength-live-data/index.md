[core](../../index.md) / [at.specure.info.strength](../index.md) / [SignalStrengthLiveData](./index.md)

# SignalStrengthLiveData

`class SignalStrengthLiveData : LiveData<`[`SignalStrengthInfo`](../-signal-strength-info/index.md)`?>, SignalStrengthListener`

LiveData that observes cellular signal strength changes

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | LiveData that observes cellular signal strength changes`SignalStrengthLiveData(signalStrengthWatcher: `[`SignalStrengthWatcher`](../-signal-strength-watcher/index.md)`)` |

### Functions

| Name | Summary |
|---|---|
| [onActive](on-active.md) | `fun onActive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onInactive](on-inactive.md) | `fun onInactive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onSignalStrengthChanged](on-signal-strength-changed.md) | Triggers when signal data of currently active network is updated NULL will be triggered if no active network avai`fun onSignalStrengthChanged(signalInfo: `[`SignalStrengthInfo`](../-signal-strength-info/index.md)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
