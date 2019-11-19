[core](../../index.md) / [at.specure.location](../index.md) / [LocationInfo](index.md) / [&lt;init&gt;](./-init-.md)

# &lt;init&gt;

`LocationInfo(location: `[`Location`](https://developer.android.com/reference/android/location/Location.html)`)``LocationInfo(latitude: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)`, longitude: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)`, hasSpeed: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, speed: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`, hasAccuracy: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, accuracy: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`, provider: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, isFromMockProvider: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, hasAltitude: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, altitude: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)`, hasBearing: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, bearing: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`, hasBearingAccuracy: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, bearingAccuracyDegrees: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`, elapsedRealtimeNanos: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`, extras: `[`Bundle`](https://developer.android.com/reference/android/os/Bundle.html)`)`

### Parameters

`latitude` - in degrees

`longitude` - in degrees

`hasSpeed` - true if speed value is valid

`speed` - in m/s

`hasAccuracy` - true if accuracy is valid

`accuracy` - in meters, radius with 68% probability

`provider` - string representing provider ("gps, network, fused")

`isFromMockProvider` - true if values are mocked

`hasAltitude` - true if altitude is valid

`altitude` - in meters

`hasBearing` - true if bearing value is valid

`bearing` - in degrees (0.0 .. 360&gt;, 0.0 is invalid value

`hasBearingAccuracy` - true if bearing accuracy is valid value

`bearingAccuracyDegrees` - one side of two-side degrees area which represents 68% probability that bearing is in that way

`elapsedRealtimeNanos` - time of location fix, in elapsed real-time since system boot

`extras` - expecting "satellites" in it or nothing