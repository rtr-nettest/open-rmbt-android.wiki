[core](../../index.md) / [at.specure.di](../index.md) / [CoreModule](./index.md)

# CoreModule

`@Module class CoreModule`

Dagger core module that provides instances used by core library

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Dagger core module that provides instances used by core library`CoreModule()` |

### Functions

| Name | Summary |
|---|---|
| [provideActiveNetworkWatcher](provide-active-network-watcher.md) | `fun provideActiveNetworkWatcher(connectivityWatcher: `[`ConnectivityWatcher`](../../at.specure.info.connectivity/-connectivity-watcher/index.md)`, wifiInfoWatcher: `[`WifiInfoWatcher`](../../at.specure.info.wifi/-wifi-info-watcher/index.md)`, cellInfoWatcher: `[`CellInfoWatcher`](../../at.specure.info.cell/-cell-info-watcher/index.md)`): `[`ActiveNetworkWatcher`](../../at.specure.info.network/-active-network-watcher/index.md) |
| [provideCellInfoWatcher](provide-cell-info-watcher.md) | `fun provideCellInfoWatcher(telephonyManager: `[`TelephonyManager`](https://developer.android.com/reference/android/telephony/TelephonyManager.html)`, subscriptionManager: `[`SubscriptionManager`](https://developer.android.com/reference/android/telephony/SubscriptionManager.html)`, locationAccess: `[`LocationAccess`](../../at.specure.util.permission/-location-access/index.md)`, phoneStateAccess: `[`PhoneStateAccess`](../../at.specure.util.permission/-phone-state-access/index.md)`, connectivityManager: `[`ConnectivityManager`](https://developer.android.com/reference/android/net/ConnectivityManager.html)`): `[`CellInfoWatcher`](../../at.specure.info.cell/-cell-info-watcher/index.md) |
| [provideConnectivityWatcher](provide-connectivity-watcher.md) | `fun provideConnectivityWatcher(connectivityManager: `[`ConnectivityManager`](https://developer.android.com/reference/android/net/ConnectivityManager.html)`): `[`ConnectivityWatcher`](../../at.specure.info.connectivity/-connectivity-watcher/index.md) |
| [provideControlEndpointProvider](provide-control-endpoint-provider.md) | `fun provideControlEndpointProvider(config: `[`Config`](../../at.specure.config/-config/index.md)`): <ERROR CLASS>` |
| [provideIpChangeWatcher](provide-ip-change-watcher.md) | `fun provideIpChangeWatcher(controlServerClient: <ERROR CLASS>, connectivityWatcher: `[`ConnectivityWatcher`](../../at.specure.info.connectivity/-connectivity-watcher/index.md)`): `[`IpChangeWatcher`](../../at.specure.info.ip/-ip-change-watcher/index.md) |
| [provideLocationAccess](provide-location-access.md) | `fun provideLocationAccess(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`LocationAccess`](../../at.specure.util.permission/-location-access/index.md) |
| [provideLocationState](provide-location-state.md) | `fun provideLocationState(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`LocationProviderStateWatcher`](../../at.specure.location/-location-provider-state-watcher/index.md) |
| [providePermissionsWatcher](provide-permissions-watcher.md) | `fun providePermissionsWatcher(locationAccess: `[`LocationAccess`](../../at.specure.util.permission/-location-access/index.md)`, phoneStateAccess: `[`PhoneStateAccess`](../../at.specure.util.permission/-phone-state-access/index.md)`): `[`PermissionsWatcher`](../../at.specure.util.permission/-permissions-watcher/index.md) |
| [providePhoneStateAccess](provide-phone-state-access.md) | `fun providePhoneStateAccess(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`PhoneStateAccess`](../../at.specure.util.permission/-phone-state-access/index.md) |
| [provideSettingRepository](provide-setting-repository.md) | `fun provideSettingRepository(controlServerClient: <ERROR CLASS>, clientUUID: `[`ClientUUID`](../../at.specure.data/-client-u-u-i-d/index.md)`, controlServerSettings: `[`ControlServerSettings`](../../at.specure.data/-control-server-settings/index.md)`, mapServerSettings: `[`MapServerSettings`](../../at.specure.data/-map-server-settings/index.md)`, termsAndConditions: `[`TermsAndConditions`](../../at.specure.data/-terms-and-conditions/index.md)`, historyFilterOptions: `[`HistoryFilterOptions`](../../at.specure.data/-history-filter-options/index.md)`): `[`SettingsRepository`](../../at.specure.repository/-settings-repository/index.md) |
| [provideSignalStrengthWatcher](provide-signal-strength-watcher.md) | `fun provideSignalStrengthWatcher(telephonyManager: `[`TelephonyManager`](https://developer.android.com/reference/android/telephony/TelephonyManager.html)`, activeNetworkWatcher: `[`ActiveNetworkWatcher`](../../at.specure.info.network/-active-network-watcher/index.md)`, wifiInfoWatcher: `[`WifiInfoWatcher`](../../at.specure.info.wifi/-wifi-info-watcher/index.md)`): `[`SignalStrengthWatcher`](../../at.specure.info.strength/-signal-strength-watcher/index.md) |
| [provideTestController](provide-test-controller.md) | `fun provideTestController(clientUUID: `[`ClientUUID`](../../at.specure.data/-client-u-u-i-d/index.md)`): `[`TestController`](../../at.specure.test/-test-controller/index.md) |
| [provideWifiInfoWatcher](provide-wifi-info-watcher.md) | `fun provideWifiInfoWatcher(wifiManager: `[`WifiManager`](https://developer.android.com/reference/android/net/wifi/WifiManager.html)`): `[`WifiInfoWatcher`](../../at.specure.info.wifi/-wifi-info-watcher/index.md) |
