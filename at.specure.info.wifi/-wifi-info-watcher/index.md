[core](../../index.md) / [at.specure.info.wifi](../index.md) / [WifiInfoWatcher](./index.md)

# WifiInfoWatcher

`interface WifiInfoWatcher`

WiFi watcher that allows to get active wifi connection information

### Properties

| Name | Summary |
|---|---|
| [activeWifiInfo](active-wifi-info.md) | Return an [WifiNetworkInfo](../../at.specure.info.network/-wifi-network-info/index.md) object if device has WiFi connection active and available`abstract val activeWifiInfo: `[`WifiNetworkInfo`](../../at.specure.info.network/-wifi-network-info/index.md)`?` |

### Inheritors

| Name | Summary |
|---|---|
| [WifiInfoWatcherImpl](../-wifi-info-watcher-impl/index.md) | Basic [WifiManager](https://developer.android.com/reference/android/net/wifi/WifiManager.html) implementation to receive WIFI network info using [android.net.wifi.WifiManager](https://developer.android.com/reference/android/net/wifi/WifiManager.html)`class WifiInfoWatcherImpl : `[`WifiInfoWatcher`](./index.md) |
