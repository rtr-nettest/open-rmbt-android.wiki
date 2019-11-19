[core](../../index.md) / [at.specure.location](../index.md) / [LocationInfo](./index.md)

# LocationInfo

`class LocationInfo`

Class suitable to display information for user, information are in human-readable form

### Types

| Name | Summary |
|---|---|
| [LocationCardinalDirections](-location-cardinal-directions/index.md) | `enum class LocationCardinalDirections` |
| [LocationProvider](-location-provider/index.md) | `enum class LocationProvider` |

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `LocationInfo(location: `[`Location`](https://developer.android.com/reference/android/location/Location.html)`)`<br>`LocationInfo(latitude: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)`, longitude: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)`, hasSpeed: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, speed: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`, hasAccuracy: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, accuracy: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`, provider: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, isFromMockProvider: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, hasAltitude: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, altitude: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)`, hasBearing: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, bearing: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`, hasBearingAccuracy: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`, bearingAccuracyDegrees: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`, elapsedRealtimeNanos: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`, extras: `[`Bundle`](https://developer.android.com/reference/android/os/Bundle.html)`)` |

### Properties

| Name | Summary |
|---|---|
| [accuracy](accuracy.md) | Accuracy in meters without unit or null if N/A`var accuracy: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) |
| [age](age.md) | `var age: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`?` |
| [altitude](altitude.md) | Altitude in meters without unit or null if N/A`var altitude: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html) |
| [bearing](bearing.md) | Get the bearing, in degrees. Bearing is the horizontal direction of travel of this device, and is not related to the device orientation. It is guaranteed to be in the range (0.0, 360.0] if the device has a bearing. If this location does not have a bearing then null is returned.`var bearing: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) |
| [bearingAccuracy](bearing-accuracy.md) | Get the estimated bearing accuracy of this location, in degrees. We define bearing accuracy at 68% confidence. Specifically, as 1-side of the 2-sided range on each side of the estimated bearing reported by getBearing(), within which there is a 68% probability of finding the true bearing. In the case where the underlying distribution is assumed Gaussian normal, this would be considered 1 standard deviation. For example, if getBearing() returns 60, and getBearingAccuracy() returns 10, then there is a 68% probability of the true bearing being between 50 and 70 degrees.`var bearingAccuracy: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) |
| [elapsedRealtimeNanos](elapsed-realtime-nanos.md) | Return the time of this fix, in elapsed real-time since system boot. This value can be reliably compared to SystemClock.elapsedRealtimeNanos(), to calculate the age of a fix and to compare Location fixes. This is reliable because elapsed real-time is guaranteed monotonic for each system boot and continues to increment even when the system is in deep sleep (unlike getTime().`var elapsedRealtimeNanos: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) |
| [hasAccuracy](has-accuracy.md) | true if location has accuracy valid`var hasAccuracy: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [hasAltitude](has-altitude.md) | true if location has altitude valid`var hasAltitude: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [hasBearing](has-bearing.md) | true if location has bearing valid`var hasBearing: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [hasBearingAccuracy](has-bearing-accuracy.md) | true if location has bearingAccuracy valid`var hasBearingAccuracy: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [hasSpeed](has-speed.md) | true if location has speed valid`var hasSpeed: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [latitude](latitude.md) | Latitude in Human readable format XX°XX.XXX'`var latitude: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html) |
| [latitudeDirection](latitude-direction.md) | Direction of latitude ([NORTH](-location-cardinal-directions/-n-o-r-t-h.md), [SOUTH](-location-cardinal-directions/-s-o-u-t-h.md)) or null if it is not defined`var latitudeDirection: LocationCardinalDirections?` |
| [locationIsMocked](location-is-mocked.md) | true if location is from mocked provider, false otherwise`var locationIsMocked: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [longitude](longitude.md) | Longitude in Human readable format XX°XX.XXX'`var longitude: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html) |
| [longitudeDirection](longitude-direction.md) | Direction of latitude ([WEST](-location-cardinal-directions/-w-e-s-t.md), [EAST](-location-cardinal-directions/-e-a-s-t.md)) or null if it is not defined`var longitudeDirection: LocationCardinalDirections?` |
| [provider](provider.md) | Provider as [LocationProvider](-location-provider/index.md)`var provider: LocationProvider` |
| [providerRaw](provider-raw.md) | Raw string of location provider from android.location.Location object`var providerRaw: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [satellites](satellites.md) | Count of available satellites or null if N/A`var satellites: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [speed](speed.md) | Speed in km/h without unit, null if N/A`var speed: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) |

### Functions

| Name | Summary |
|---|---|
| [updateAge](update-age.md) | Updates age according current time`fun updateAge(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
