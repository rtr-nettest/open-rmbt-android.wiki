[core](../../index.md) / [at.specure.measurement](../index.md) / [MeasurementProducer](./index.md)

# MeasurementProducer

`interface MeasurementProducer`

### Properties

| Name | Summary |
|---|---|
| [downloadSpeedBps](download-speed-bps.md) | `abstract val downloadSpeedBps: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) |
| [measurementProgress](measurement-progress.md) | `abstract val measurementProgress: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [measurementState](measurement-state.md) | `abstract val measurementState: `[`MeasurementState`](../-measurement-state/index.md) |
| [networkInfo](network-info.md) | `abstract val networkInfo: `[`NetworkInfo`](../../at.specure.info.network/-network-info/index.md)`?` |
| [pingMs](ping-ms.md) | `abstract val pingMs: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) |
| [signalStrengthInfo](signal-strength-info.md) | `abstract val signalStrengthInfo: `[`SignalStrengthInfo`](../../at.specure.info.strength/-signal-strength-info/index.md)`?` |
| [uploadSpeedBps](upload-speed-bps.md) | `abstract val uploadSpeedBps: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) |

### Functions

| Name | Summary |
|---|---|
| [addClient](add-client.md) | `abstract fun addClient(client: `[`MeasurementClient`](../-measurement-client/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeClient](remove-client.md) | `abstract fun removeClient(client: `[`MeasurementClient`](../-measurement-client/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [startTests](start-tests.md) | `abstract fun startTests(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [stopTests](stop-tests.md) | `abstract fun stopTests(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
