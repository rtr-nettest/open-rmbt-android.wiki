[core](../../index.md) / [at.specure.location](../index.md) / [LocationWatcher](./index.md)

# LocationWatcher

`interface LocationWatcher`

### Types

| Name | Summary |
|---|---|
| [LocationInfoChangeListener](-location-info-change-listener/index.md) | Interface responsible for delivering location info changes`interface LocationInfoChangeListener` |

### Functions

| Name | Summary |
|---|---|
| [addLocationInfoListener](add-location-info-listener.md) | Add listener to listen for location info changes`abstract fun addLocationInfoListener(listener: LocationInfoChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [getLatestLocation](get-latest-location.md) | Returns the most fresh location or null when it is not available`abstract fun getLatestLocation(): `[`Location`](https://developer.android.com/reference/android/location/Location.html)`?` |
| [getLatestLocationInfo](get-latest-location-info.md) | Returns the most fresh location information or null when it is not available`abstract fun getLatestLocationInfo(): `[`LocationInfo`](../-location-info/index.md)`?` |
| [removeLocationInfoListener](remove-location-info-listener.md) | Remove listener from listening for location info changes`abstract fun removeLocationInfoListener(listener: LocationInfoChangeListener): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Companion Object Properties

| Name | Summary |
|---|---|
| [MINIMUM_DISTANCE_METERS](-m-i-n-i-m-u-m_-d-i-s-t-a-n-c-e_-m-e-t-e-r-s.md) | `const val MINIMUM_DISTANCE_METERS: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html) |
| [MINIMUM_UPDATE_TIME_MS](-m-i-n-i-m-u-m_-u-p-d-a-t-e_-t-i-m-e_-m-s.md) | `const val MINIMUM_UPDATE_TIME_MS: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) |
