[core](../../index.md) / [at.specure.info.network](../index.md) / [WifiNetworkInfo](index.md) / [ssid](./ssid.md)

# ssid

`val ssid: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

Returns the service set identifier (SSID) of the current 802.11 network.
If the SSID can be decoded as UTF-8, it will be returned surrounded by double
quotation marks. Otherwise, it is returned as a string of hex digits. The
SSID may be &amp;lt;unknown ssid&amp;gt; if there is no network currently connected,
or if the caller has insufficient permissions to access the SSID.

