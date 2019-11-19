[core](../../index.md) / [at.specure.info.connectivity](../index.md) / [ConnectivityInfo](./index.md)

# ConnectivityInfo

`data class ConnectivityInfo`

Represents short info available for active network

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Represents short info available for active network`ConnectivityInfo(netId: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, transportType: `[`TransportType`](../../at.specure.info/-transport-type/index.md)`, capabilities: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`NetworkCapability`](../../at.specure.info/-network-capability/index.md)`>, linkDownstreamBandwidthKbps: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, linkUpstreamBandwidthKbps: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [capabilities](capabilities.md) | Contains all the capabilities of the network`val capabilities: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`NetworkCapability`](../../at.specure.info/-network-capability/index.md)`>` |
| [linkDownstreamBandwidthKbps](link-downstream-bandwidth-kbps.md) | Retrieves the downstream bandwidth for this network in Kbps.  This always only refers to the estimated first hop downstream transport (network to device) bandwidth.`val linkDownstreamBandwidthKbps: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [linkUpstreamBandwidthKbps](link-upstream-bandwidth-kbps.md) | Retrieves the upstream bandwidth for this network in Kbps.  This always only refers to the estimated first hop upstream transport (device to network)  bandwidth.`val linkUpstreamBandwidthKbps: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [netId](net-id.md) | Network Id netId from [android.net.NetworkCapabilities](https://developer.android.com/reference/android/net/NetworkCapabilities.html)`val netId: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [transportType](transport-type.md) | Defines transport type of network`val transportType: `[`TransportType`](../../at.specure.info/-transport-type/index.md) |
