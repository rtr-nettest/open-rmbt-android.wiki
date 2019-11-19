[core](../../index.md) / [at.specure.test](../index.md) / [TestProgressListener](./index.md)

# TestProgressListener

`interface TestProgressListener`

### Functions

| Name | Summary |
|---|---|
| [onDownloadSpeedChanged](on-download-speed-changed.md) | `abstract fun onDownloadSpeedChanged(speedBps: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onPingChanged](on-ping-changed.md) | `abstract fun onPingChanged(pingMs: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onProgressChanged](on-progress-changed.md) | `abstract fun onProgressChanged(state: `[`MeasurementState`](../../at.specure.measurement/-measurement-state/index.md)`, progress: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onUploadSpeedChanged](on-upload-speed-changed.md) | `abstract fun onUploadSpeedChanged(speedBps: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
