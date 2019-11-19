[core](../../../index.md) / [at.specure.info.strength](../../index.md) / [SignalStrengthWatcher](../index.md) / [SignalStrengthListener](./index.md)

# SignalStrengthListener

`interface SignalStrengthListener`

Callback that is used by [SignalStrengthWatcher](../index.md) to receive [SignalStrengthInfo](../../-signal-strength-info/index.md) updates of currently active network

### Functions

| Name | Summary |
|---|---|
| [onSignalStrengthChanged](on-signal-strength-changed.md) | Triggers when signal data of currently active network is updated NULL will be triggered if no active network avai`abstract fun onSignalStrengthChanged(signalInfo: `[`SignalStrengthInfo`](../../-signal-strength-info/index.md)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
