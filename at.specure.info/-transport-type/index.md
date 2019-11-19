[core](../../index.md) / [at.specure.info](../index.md) / [TransportType](./index.md)

# TransportType

`enum class TransportType`

Enum that represents [android.net.NetworkCapabilities](https://developer.android.com/reference/android/net/NetworkCapabilities.html) constants for transport types

### Enum Values

| Name | Summary |
|---|---|
| [CELLULAR](-c-e-l-l-u-l-a-r.md) | Indicates this network uses a Cellular transport. |
| [WIFI](-w-i-f-i.md) | Indicates this network uses a Wi-Fi transport. |
| [BLUETOOTH](-b-l-u-e-t-o-o-t-h.md) | Indicates this network uses a Bluetooth transport. |
| [ETHERNET](-e-t-h-e-r-n-e-t.md) | Indicates this network uses an Ethernet transport. |
| [VPN](-v-p-n.md) | Indicates this network uses a VPN transport. |
| [WIFI_AWARE](-w-i-f-i_-a-w-a-r-e.md) | Indicates this network uses a Wi-Fi Aware transport. |
| [LOWPAN](-l-o-w-p-a-n.md) | Indicates this network uses a LoWPAN transport. |

### Properties

| Name | Summary |
|---|---|
| [value](value.md) | Value that corresponds to one of [android.net.NetworkCapabilities](https://developer.android.com/reference/android/net/NetworkCapabilities.html) TRANSPORT_* constants`val value: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

### Companion Object Properties

| Name | Summary |
|---|---|
| [supportedTransports](supported-transports.md) | Returns list of supported transport types by this Android OS version`val supportedTransports: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`TransportType`](./index.md)`>` |

### Companion Object Functions

| Name | Summary |
|---|---|
| [fromNetworkCapability](from-network-capability.md) | `fun fromNetworkCapability(capabilities: `[`NetworkCapabilities`](https://developer.android.com/reference/android/net/NetworkCapabilities.html)`): `[`TransportType`](./index.md) |
