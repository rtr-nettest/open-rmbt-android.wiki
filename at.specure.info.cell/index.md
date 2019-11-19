[core](../index.md) / [at.specure.info.cell](./index.md)

## Package at.specure.info.cell

### Types

| Name | Summary |
|---|---|
| [CellChannelAttribution](-cell-channel-attribution/index.md) | Channel attribution type`enum class CellChannelAttribution` |
| [CellInfoLiveData](-cell-info-live-data/index.md) | LiveData that observes changes of cellular network from [CellInfoWatcher](-cell-info-watcher/index.md) If no active or cellular connection is available null well be posted`class CellInfoLiveData : LiveData<`[`CellNetworkInfo`](-cell-network-info/index.md)`?>, CellInfoChangeListener` |
| [CellInfoWatcher](-cell-info-watcher/index.md) | Watcher that is responsible for tracking cellular connection info`interface CellInfoWatcher` |
| [CellInfoWatcherImpl](-cell-info-watcher-impl/index.md) | Default implementation of [CellInfoWatcher](-cell-info-watcher/index.md) that is using to track Cellular network information`class CellInfoWatcherImpl : `[`CellInfoWatcher`](-cell-info-watcher/index.md)`, LocationAccessChangeListener, PhoneStateAccessChangeListener` |
| [CellNetworkInfo](-cell-network-info/index.md) | Cellular Network information`class CellNetworkInfo : `[`NetworkInfo`](../at.specure.info.network/-network-info/index.md) |
| [CellTechnology](-cell-technology/index.md) | Mobile network technology generations`enum class CellTechnology` |
