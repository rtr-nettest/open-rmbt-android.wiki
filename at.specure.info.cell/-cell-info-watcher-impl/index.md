[core](../../index.md) / [at.specure.info.cell](../index.md) / [CellInfoWatcherImpl](./index.md)

# CellInfoWatcherImpl

`class CellInfoWatcherImpl : `[`CellInfoWatcher`](../-cell-info-watcher/index.md)`, LocationAccessChangeListener, PhoneStateAccessChangeListener`

Default implementation of [CellInfoWatcher](../-cell-info-watcher/index.md) that is using to track Cellular network information

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Default implementation of [CellInfoWatcher](../-cell-info-watcher/index.md) that is using to track Cellular network information`CellInfoWatcherImpl(telephonyManager: `[`TelephonyManager`](https://developer.android.com/reference/android/telephony/TelephonyManager.html)`, subscriptionManager: `[`SubscriptionManager`](https://developer.android.com/reference/android/telephony/SubscriptionManager.html)`, locationAccess: `[`LocationAccess`](../../at.specure.util.permission/-location-access/index.md)`, phoneStateAccess: `[`PhoneStateAccess`](../../at.specure.util.permission/-phone-state-access/index.md)`, connectivityManager: `[`ConnectivityManager`](https://developer.android.com/reference/android/net/ConnectivityManager.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [activeNetwork](active-network.md) | Currently active data cellular network NULL if there is no active cellular network`val activeNetwork: `[`CellNetworkInfo`](../-cell-network-info/index.md)`?` |

### Functions

| Name | Summary |
|---|---|
| [addListener](add-listener.md) | Add listener to observe cell network changes`fun addListener(listener: CellInfoChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onLocationAccessChanged](on-location-access-changed.md) | Will be triggered when location permission was changed`fun onLocationAccessChanged(isAllowed: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onPhoneStateAccessChanged](on-phone-state-access-changed.md) | Will be triggered when phone state permission was changed`fun onPhoneStateAccessChanged(isAllowed: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [removeListener](remove-listener.md) | Remove listener from observing cell network changes`fun removeListener(listener: CellInfoChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
