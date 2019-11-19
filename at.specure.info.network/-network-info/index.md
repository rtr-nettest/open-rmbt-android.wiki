[core](../../index.md) / [at.specure.info.network](../index.md) / [NetworkInfo](./index.md)

# NetworkInfo

`abstract class NetworkInfo`

Base class that represents network information

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Base class that represents network information`NetworkInfo(type: `[`TransportType`](../../at.specure.info/-transport-type/index.md)`)` |

### Properties

| Name | Summary |
|---|---|
| [name](name.md) | Name of network`abstract val name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [type](type.md) | `val type: `[`TransportType`](../../at.specure.info/-transport-type/index.md) |

### Inheritors

| Name | Summary |
|---|---|
| [CellNetworkInfo](../../at.specure.info.cell/-cell-network-info/index.md) | Cellular Network information`class CellNetworkInfo : `[`NetworkInfo`](./index.md) |
| [WifiNetworkInfo](../-wifi-network-info/index.md) | Data object that contains information about WiFi network`open class WifiNetworkInfo : `[`NetworkInfo`](./index.md) |
