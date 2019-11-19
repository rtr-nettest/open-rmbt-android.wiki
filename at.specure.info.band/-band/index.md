[core](../../index.md) / [at.specure.info.band](../index.md) / [Band](./index.md)

# Band

`abstract class Band`

Base class for network band information

**See Also**

[WifiBand](../-wifi-band/index.md)

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Base class for network band information`Band()` |

### Properties

| Name | Summary |
|---|---|
| [informalName](informal-name.md) | Band's informal name that can be displayed to the user`abstract val informalName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

### Inheritors

| Name | Summary |
|---|---|
| [CellBand](../-cell-band/index.md) | Contains information about cellular band and frequency available for current network`data class CellBand : `[`Band`](./index.md) |
| [WifiBand](../-wifi-band/index.md) | Contains information about wlan band and frequency available for current network`data class WifiBand : `[`Band`](./index.md) |
