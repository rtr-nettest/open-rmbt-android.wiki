[core](../../index.md) / [at.specure.measurement](../index.md) / [MeasurementClient](./index.md)

# MeasurementClient

`interface MeasurementClient`

### Functions

| Name | Summary |
|---|---|
| [onActiveNetworkChanged](on-active-network-changed.md) | `abstract fun onActiveNetworkChanged(networkInfo: `[`NetworkInfo`](../../at.specure.info.network/-network-info/index.md)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onDownloadSpeedChanged](on-download-speed-changed.md) | `abstract fun onDownloadSpeedChanged(speedBps: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onMeasurementError](on-measurement-error.md) | `abstract fun onMeasurementError(error: <ERROR CLASS>): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onMeasurementFinish](on-measurement-finish.md) | `abstract fun onMeasurementFinish(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onPingChanged](on-ping-changed.md) | `abstract fun onPingChanged(pingMs: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onProgressChanged](on-progress-changed.md) | `abstract fun onProgressChanged(state: `[`MeasurementState`](../-measurement-state/index.md)`, progress: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onSignalChanged](on-signal-changed.md) | `abstract fun onSignalChanged(signalStrengthInfo: `[`SignalStrengthInfo`](../../at.specure.info.strength/-signal-strength-info/index.md)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onUploadSpeedChanged](on-upload-speed-changed.md) | `abstract fun onUploadSpeedChanged(speedBps: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
