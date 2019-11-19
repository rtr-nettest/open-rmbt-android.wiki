[core](../../index.md) / [at.specure.info.band](../index.md) / [WifiBand](./index.md)

# WifiBand

`data class WifiBand : `[`Band`](../-band/index.md)

Contains information about wlan band and frequency available for current network

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Contains information about wlan band and frequency available for current network`WifiBand(frequency: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, channelNumber: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [channelNumber](channel-number.md) | Channel number of current network`val channelNumber: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [frequency](frequency.md) | wlan frequency in Hz`val frequency: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [informalName](informal-name.md) | Band's informal name that can be displayed to the user`val informalName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [name](name.md) | Frequency group of current network in human-readable format`val name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

### Companion Object Functions

| Name | Summary |
|---|---|
| [fromFrequency](from-frequency.md) | Returns [WifiBand](./index.md) by frequency value`fun fromFrequency(frequency: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`WifiBand`](./index.md) |
