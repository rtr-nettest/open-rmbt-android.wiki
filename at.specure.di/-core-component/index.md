[core](../../index.md) / [at.specure.di](../index.md) / [CoreComponent](./index.md)

# CoreComponent

`interface CoreComponent`

Core component interface that must be extended by main Dagger component to contribute injections

### Functions

| Name | Summary |
|---|---|
| [inject](inject.md) | `abstract fun inject(settingsWorker: `[`SettingsWorker`](../../at.specure.worker.request/-settings-worker/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>`abstract fun inject(service: `[`MeasurementService`](../../at.specure.measurement/-measurement-service/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Inheritors

| Name | Summary |
|---|---|
| [CoreInjector](../-core-injector/index.md) | `object CoreInjector : `[`CoreComponent`](./index.md) |
