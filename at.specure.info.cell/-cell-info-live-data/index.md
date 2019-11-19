[core](../../index.md) / [at.specure.info.cell](../index.md) / [CellInfoLiveData](./index.md)

# CellInfoLiveData

`class CellInfoLiveData : LiveData<`[`CellNetworkInfo`](../-cell-network-info/index.md)`?>, CellInfoChangeListener`

LiveData that observes changes of cellular network from [CellInfoWatcher](../-cell-info-watcher/index.md)
If no active or cellular connection is available null well be posted

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | LiveData that observes changes of cellular network from [CellInfoWatcher](../-cell-info-watcher/index.md) If no active or cellular connection is available null well be posted`CellInfoLiveData(cellInfoWatcher: `[`CellInfoWatcher`](../-cell-info-watcher/index.md)`)` |

### Functions

| Name | Summary |
|---|---|
| [onActive](on-active.md) | `fun onActive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onCellInfoChanged](on-cell-info-changed.md) | When cellular network change is detected this callback will be triggered if no active network or cell network is available null will be returned`fun onCellInfoChanged(activeNetwork: `[`CellNetworkInfo`](../-cell-network-info/index.md)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onInactive](on-inactive.md) | `fun onInactive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
