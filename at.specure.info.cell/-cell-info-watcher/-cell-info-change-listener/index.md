[core](../../../index.md) / [at.specure.info.cell](../../index.md) / [CellInfoWatcher](../index.md) / [CellInfoChangeListener](./index.md)

# CellInfoChangeListener

`interface CellInfoChangeListener`

Callback that is used to observe cellular network changes tracked by [CellInfoWatcher](../index.md)

### Functions

| Name | Summary |
|---|---|
| [onCellInfoChanged](on-cell-info-changed.md) | When cellular network change is detected this callback will be triggered if no active network or cell network is available null will be returned`abstract fun onCellInfoChanged(activeNetwork: `[`CellNetworkInfo`](../../-cell-network-info/index.md)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
