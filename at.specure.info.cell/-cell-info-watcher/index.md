[core](../../index.md) / [at.specure.info.cell](../index.md) / [CellInfoWatcher](./index.md)

# CellInfoWatcher

`interface CellInfoWatcher`

Watcher that is responsible for tracking cellular connection info

### Types

| Name | Summary |
|---|---|
| [CellInfoChangeListener](-cell-info-change-listener/index.md) | Callback that is used to observe cellular network changes tracked by [CellInfoWatcher](./index.md)`interface CellInfoChangeListener` |

### Properties

| Name | Summary |
|---|---|
| [activeNetwork](active-network.md) | Currently active data cellular network NULL if there is no active cellular network`abstract val activeNetwork: `[`CellNetworkInfo`](../-cell-network-info/index.md)`?` |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to observe cell network changes`abstract fun addListener(listener: CellInfoChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from observing cell network changes`abstract fun removeListener(listener: CellInfoChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Inheritors

| Name | Summary |
|---|---|
| [CellInfoWatcherImpl](../-cell-info-watcher-impl/index.md) | Default implementation of [CellInfoWatcher](./index.md) that is using to track Cellular network information`class CellInfoWatcherImpl : `[`CellInfoWatcher`](./index.md)`, LocationAccessChangeListener, PhoneStateAccessChangeListener` |
