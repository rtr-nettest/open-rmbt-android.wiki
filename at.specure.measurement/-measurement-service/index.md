[core](../../index.md) / [at.specure.measurement](../index.md) / [MeasurementService](./index.md)

# MeasurementService

`class MeasurementService : LifecycleService`

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `MeasurementService()` |

### Properties

| Name | Summary |
|---|---|
| [activeNetworkLiveData](active-network-live-data.md) | `lateinit var activeNetworkLiveData: `[`ActiveNetworkLiveData`](../../at.specure.info.network/-active-network-live-data/index.md) |
| [runner](runner.md) | `lateinit var runner: `[`TestController`](../../at.specure.test/-test-controller/index.md) |
| [signalStrengthLiveData](signal-strength-live-data.md) | `lateinit var signalStrengthLiveData: `[`SignalStrengthLiveData`](../../at.specure.info.strength/-signal-strength-live-data/index.md) |

### Functions

| Name | Summary |
|---|---|
| [onBind](on-bind.md) | `fun onBind(intent: `[`Intent`](https://developer.android.com/reference/android/content/Intent.html)`): `[`IBinder`](https://developer.android.com/reference/android/os/IBinder.html)`?` |
| [onCreate](on-create.md) | `fun onCreate(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onStartCommand](on-start-command.md) | `fun onStartCommand(intent: `[`Intent`](https://developer.android.com/reference/android/content/Intent.html)`, flags: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, startId: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [onUnbind](on-unbind.md) | `fun onUnbind(intent: `[`Intent`](https://developer.android.com/reference/android/content/Intent.html)`?): `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |

### Companion Object Functions

| Name | Summary |
|---|---|
| [intent](intent.md) | `fun intent(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`Intent`](https://developer.android.com/reference/android/content/Intent.html) |
| [startTests](start-tests.md) | `fun startTests(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [stopTests](stop-tests.md) | `fun stopTests(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
