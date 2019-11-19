[core](../../index.md) / [at.specure.info.cell](../index.md) / [CellNetworkInfo](./index.md)

# CellNetworkInfo

`class CellNetworkInfo : `[`NetworkInfo`](../../at.specure.info.network/-network-info/index.md)

Cellular Network information

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Cellular Network information`CellNetworkInfo(providerName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, band: `[`CellBand`](../../at.specure.info.band/-cell-band/index.md)`?, networkType: `[`MobileNetworkType`](../../at.specure.info.network/-mobile-network-type/index.md)`)` |

### Properties

| Name | Summary |
|---|---|
| [band](band.md) | Cell band information of current network`val band: `[`CellBand`](../../at.specure.info.band/-cell-band/index.md)`?` |
| [name](name.md) | Name of network`val name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [networkType](network-type.md) | Detailed Cellular Network type`val networkType: `[`MobileNetworkType`](../../at.specure.info.network/-mobile-network-type/index.md) |
| [providerName](provider-name.md) | Provider or sim operator name`val providerName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

### Companion Object Functions

| Name | Summary |
|---|---|
| [from](from.md) | Creates [CellNetworkInfo](./index.md) from initial data objects`fun from(info: `[`CellInfo`](https://developer.android.com/reference/android/telephony/CellInfo.html)`, subscriptionInfo: `[`SubscriptionInfo`](https://developer.android.com/reference/android/telephony/SubscriptionInfo.html)`, networkType: `[`MobileNetworkType`](../../at.specure.info.network/-mobile-network-type/index.md)`): `[`CellNetworkInfo`](./index.md) |
