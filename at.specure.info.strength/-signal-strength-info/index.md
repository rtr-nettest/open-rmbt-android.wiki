[core](../../index.md) / [at.specure.info.strength](../index.md) / [SignalStrengthInfo](./index.md)

# SignalStrengthInfo

`data class SignalStrengthInfo`

Class that contains data about signal strength

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Class that contains data about signal strength`SignalStrengthInfo(transport: `[`TransportType`](../../at.specure.info/-transport-type/index.md)`, value: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`?, rsrq: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`?, signalLevel: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, min: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, max: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [max](max.md) | Maximum signal value for current network type in dBm`val max: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [min](min.md) | Minimum signal value for current network type in dBm`val min: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [rsrq](rsrq.md) | RSRQ in db`val rsrq: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`?` |
| [signalLevel](signal-level.md) | Signal level in range 0..4`val signalLevel: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [transport](transport.md) | Transport type of network`val transport: `[`TransportType`](../../at.specure.info/-transport-type/index.md) |
| [value](value.md) | Signal strength in dBm`val value: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`?` |
