[core](../../index.md) / [at.specure.info.network](../index.md) / [WifiNetworkInfo](./index.md)

# WifiNetworkInfo

`open class WifiNetworkInfo : `[`NetworkInfo`](../-network-info/index.md)

Data object that contains information about WiFi network

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Data object that contains information about WiFi network`WifiNetworkInfo(bssid: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?, band: `[`WifiBand`](../../at.specure.info.band/-wifi-band/index.md)`, isSSIDHidden: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, ipAddress: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?, linkSpeed: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, networkId: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, rssi: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, signalLevel: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, ssid: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, supplicantState: `[`SupplicantState`](https://developer.android.com/reference/android/net/wifi/SupplicantState.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [band](band.md) | Wifi Band and frequency information`val band: `[`WifiBand`](../../at.specure.info.band/-wifi-band/index.md) |
| [bssid](bssid.md) | Return the basic service set identifier (BSSID) of the current access point. The BSSID in the form of a six-byte MAC address: {@code XX:XX:XX:XX:XX:XX}, may be {@code null} if there is no network currently connected.`val bssid: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [ipAddress](ip-address.md) | Device IP address in WiFi network`val ipAddress: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [isSSIDHidden](is-s-s-i-d-hidden.md) | {@code true} if this network does not broadcast its SSID, so an SSID-specific probe request must be used for scans.`val isSSIDHidden: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [linkSpeed](link-speed.md) | The current link speed in Mbps.`val linkSpeed: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [name](name.md) | Name of network`open val name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [networkId](network-id.md) | Each configured network has a unique small integer ID, used to identify the network when performing operations on the supplicant. This method returns the ID for the currently connected network. Network ID, or -1 if there is no currently connected network`val networkId: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [rssi](rssi.md) | Returns the received signal strength indicator of the current 802.11 network, in dBm.`val rssi: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [signalLevel](signal-level.md) | Wifi signal level in range from 0 to 100`val signalLevel: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [ssid](ssid.md) | Returns the service set identifier (SSID) of the current 802.11 network. If the SSID can be decoded as UTF-8, it will be returned surrounded by double quotation marks. Otherwise, it is returned as a string of hex digits. The SSID may be &amp;lt;unknown ssid&amp;gt; if there is no network currently connected, or if the caller has insufficient permissions to access the SSID.`val ssid: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [supplicantState](supplicant-state.md) | Return the detailed state of the supplicant's negotiation with an access point, in the form of a [android.net.wifi.SupplicantState](https://developer.android.com/reference/android/net/wifi/SupplicantState.html) object.`val supplicantState: `[`SupplicantState`](https://developer.android.com/reference/android/net/wifi/SupplicantState.html) |
