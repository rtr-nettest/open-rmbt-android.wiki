[core](../../index.md) / [at.specure.info.ip](../index.md) / [IpInfo](./index.md)

# IpInfo

`data class IpInfo`

Data class that describes IPv6 state

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Data class that describes IPv6 state`IpInfo(protocol: <ERROR CLASS>, privateAddress: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?, publicAddress: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?, ipStatus: `[`IpStatus`](../-ip-status/index.md)`)` |

### Properties

| Name | Summary |
|---|---|
| [ipStatus](ip-status.md) | Ip status regarding to values from [IpStatus](../-ip-status/index.md)`val ipStatus: `[`IpStatus`](../-ip-status/index.md) |
| [privateAddress](private-address.md) | Private address of device in the local network`val privateAddress: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [protocol](protocol.md) | Ip protocol used [IpProtocol.V4](#) or [IpProtocol.V6](#)`val protocol: <ERROR CLASS>` |
| [publicAddress](public-address.md) | Public address of network`val publicAddress: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
