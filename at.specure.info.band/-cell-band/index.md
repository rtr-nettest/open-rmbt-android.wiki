[core](../../index.md) / [at.specure.info.band](../index.md) / [CellBand](./index.md)

# CellBand

`data class CellBand : `[`Band`](../-band/index.md)

Contains information about cellular band and frequency available for current network

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Contains information about cellular band and frequency available for current network`CellBand(band: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, channelAttribution: `[`CellChannelAttribution`](../../at.specure.info.cell/-cell-channel-attribution/index.md)`, channel: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?, frequencyDL: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)`, frequencyUL: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [band](band.md) | Network channel band`val band: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [channel](channel.md) | Channel Number for [CellChannelAttribution.EARFCN](../../at.specure.info.cell/-cell-channel-attribution/-e-a-r-f-c-n.md) LTE technology - earfcn for [CellChannelAttribution.UARFCN](../../at.specure.info.cell/-cell-channel-attribution/-u-a-r-f-c-n.md) WCDMA technology - uarfcn for [CellChannelAttribution.ARFCN](../../at.specure.info.cell/-cell-channel-attribution/-a-r-f-c-n.md) GSM technology - arfcn`val channel: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [channelAttribution](channel-attribution.md) | Network channel attribution for current network`val channelAttribution: `[`CellChannelAttribution`](../../at.specure.info.cell/-cell-channel-attribution/index.md) |
| [frequencyDL](frequency-d-l.md) | Download frequency in mdB`val frequencyDL: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html) |
| [frequencyUL](frequency-u-l.md) | Download frequency in mdB`val frequencyUL: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html) |
| [informalName](informal-name.md) | Band's informal name that can be displayed to the user`val informalName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [name](name.md) | Band name`val name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |

### Companion Object Functions

| Name | Summary |
|---|---|
| [fromChannelNumber](from-channel-number.md) | `fun fromChannelNumber(channel: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, channelAttribution: `[`CellChannelAttribution`](../../at.specure.info.cell/-cell-channel-attribution/index.md)`): `[`CellBand`](./index.md)`?` |
