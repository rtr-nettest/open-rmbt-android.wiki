[core](../../index.md) / [at.specure.info](../index.md) / [NetworkCapability](./index.md)

# NetworkCapability

`enum class NetworkCapability`

Enum that represents network capability constants from [android.net.NetworkCapabilities](https://developer.android.com/reference/android/net/NetworkCapabilities.html)

### Enum Values

| Name | Summary |
|---|---|
| [MMS](-m-m-s.md) | Indicates this is a network that has the ability to reach the carrier's MMSC for sending and receiving MMS messages. |
| [SUPL](-s-u-p-l.md) | Indicates this is a network that has the ability to reach the carrier's SUPL server(NetworkCapabilities.), used to retrieve GPS information. |
| [DUN](-d-u-n.md) | Indicates this is a network that has the ability to reach the carrier's DUN or tethering gateway. |
| [FOTA](-f-o-t-a.md) | Indicates this is a network that has the ability to reach the carrier's FOTA portal(NetworkCapabilities.), used for over the air updates. |
| [IMS](-i-m-s.md) | Indicates this is a network that has the ability to reach the carrier's IMS servers(NetworkCapabilities.), used for network registration and signaling. |
| [CBS](-c-b-s.md) | Indicates this is a network that has the ability to reach the carrier's CBS servers(NetworkCapabilities.), used for carrier specific services. |
| [WIFI_P2P](-w-i-f-i_-p2-p.md) | Indicates this is a network that has the ability to reach a Wi-Fi direct peer. |
| [IA](-i-a.md) | Indicates this is a network that has the ability to reach a carrier's Initial Attach servers. |
| [RCS](-r-c-s.md) | Indicates this is a network that has the ability to reach a carrier's RCS servers(NetworkCapabilities.), used for Rich Communication Services. |
| [XCAP](-x-c-a-p.md) | Indicates this is a network that has the ability to reach a carrier's XCAP servers(NetworkCapabilities.), used for configuration and control. |
| [EIMS](-e-i-m-s.md) | Indicates this is a network that has the ability to reach a carrier's Emergency IMS servers or other services(NetworkCapabilities.), used for network signaling during emergency calls. |
| [NOT_METERED](-n-o-t_-m-e-t-e-r-e-d.md) | Indicates that this network is unmetered. |
| [INTERNET](-i-n-t-e-r-n-e-t.md) | Indicates that this network should be able to reach the internet. |
| [NOT_RESTRICTED](-n-o-t_-r-e-s-t-r-i-c-t-e-d.md) | Indicates that this network is available for general use.  If this is not set applications should not attempt to communicate on this network.  Note that this is simply informative and not enforcement - enforcement is handled via other means. Set by default. |
| [TRUSTED](-t-r-u-s-t-e-d.md) | Indicates that the user has indicated implicit trust of this network.  This generally means it's a sim-selected carrier(NetworkCapabilities.), a plugged in ethernet(NetworkCapabilities.), a paired BT device or a wifi the user asked to connect to.  Untrusted networks are probably limited to unknown wifi AP.  Set by default. |
| [NOT_VPN](-n-o-t_-v-p-n.md) | Indicates that this network is not a VPN.  This capability is set by default and should be explicitly cleared for VPN networks. |
| [VALIDATED](-v-a-l-i-d-a-t-e-d.md) | Indicates that connectivity on this network was successfully validated. For example(NetworkCapabilities.), for a network with NET_CAPABILITY_INTERNET(NetworkCapabilities.), it means that Internet connectivity was successfully detected. |
| [CAPTIVE_PORTAL](-c-a-p-t-i-v-e_-p-o-r-t-a-l.md) | Indicates that this network was found to have a captive portal in place last time it was probed. |
| [NOT_ROAMING](-n-o-t_-r-o-a-m-i-n-g.md) | Indicates that this network is not roaming. |
| [FOREGROUND](-f-o-r-e-g-r-o-u-n-d.md) | Indicates that this network is available for use by apps(NetworkCapabilities.), and not a network that is being kept up in the background to facilitate fast network switching. |
| [NOT_CONGESTED](-n-o-t_-c-o-n-g-e-s-t-e-d.md) | Indicates that this network is not congested. |
| [NOT_SUSPENDED](-n-o-t_-s-u-s-p-e-n-d-e-d.md) | Indicates that this network is not currently suspended. |

### Properties

| Name | Summary |
|---|---|
| [value](value.md) | Value that corresponds to one of [android.net.NetworkCapabilities](https://developer.android.com/reference/android/net/NetworkCapabilities.html) NET_CAPABILITY_* constants`val value: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

### Companion Object Properties

| Name | Summary |
|---|---|
| [supportedCapabilities](supported-capabilities.md) | Returns list of supported capabilities by this Android OS version`val supportedCapabilities: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`NetworkCapability`](./index.md)`>` |

### Companion Object Functions

| Name | Summary |
|---|---|
| [fromNetworkCapability](from-network-capability.md) | `fun fromNetworkCapability(capabilities: `[`NetworkCapabilities`](https://developer.android.com/reference/android/net/NetworkCapabilities.html)`): `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`NetworkCapability`](./index.md)`>` |
