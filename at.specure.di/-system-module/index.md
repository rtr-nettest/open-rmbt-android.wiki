[core](../../index.md) / [at.specure.di](../index.md) / [SystemModule](./index.md)

# SystemModule

`@Module class SystemModule`

Dagger module that provides android system dependencies

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Dagger module that provides android system dependencies`SystemModule()` |

### Functions

| Name | Summary |
|---|---|
| [provideConnectivityManager](provide-connectivity-manager.md) | `fun provideConnectivityManager(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`ConnectivityManager`](https://developer.android.com/reference/android/net/ConnectivityManager.html) |
| [provideSubscriptionManager](provide-subscription-manager.md) | `fun provideSubscriptionManager(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`SubscriptionManager`](https://developer.android.com/reference/android/telephony/SubscriptionManager.html) |
| [provideTelephonyManager](provide-telephony-manager.md) | `fun provideTelephonyManager(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`TelephonyManager`](https://developer.android.com/reference/android/telephony/TelephonyManager.html) |
| [provideWifiManager](provide-wifi-manager.md) | `fun provideWifiManager(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`WifiManager`](https://developer.android.com/reference/android/net/wifi/WifiManager.html) |
