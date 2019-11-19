[core](../index.md) / [at.specure.info.connectivity](./index.md)

## Package at.specure.info.connectivity

### Types

| Name | Summary |
|---|---|
| [ConnectivityInfo](-connectivity-info/index.md) | Represents short info available for active network`data class ConnectivityInfo` |
| [ConnectivityInfoLiveData](-connectivity-info-live-data/index.md) | LiveData that observes changes of [ConnectivityInfo](-connectivity-info/index.md) from [ConnectivityWatcher](-connectivity-watcher/index.md) If no active connection is available null well be posted`class ConnectivityInfoLiveData : LiveData<`[`ConnectivityInfo`](-connectivity-info/index.md)`?>, ConnectivityChangeListener` |
| [ConnectivityWatcher](-connectivity-watcher/index.md) | Watcher that is responsible for tracking active network state`interface ConnectivityWatcher` |
| [ConnectivityWatcherImpl](-connectivity-watcher-impl/index.md) | Basic implementation of [ConnectivityWatcher](-connectivity-watcher/index.md) to track connectivity changes using [android.net.ConnectivityManager](https://developer.android.com/reference/android/net/ConnectivityManager.html)`class ConnectivityWatcherImpl : `[`ConnectivityWatcher`](-connectivity-watcher/index.md) |
