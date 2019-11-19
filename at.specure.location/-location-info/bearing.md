[core](../../index.md) / [at.specure.location](../index.md) / [LocationInfo](index.md) / [bearing](./bearing.md)

# bearing

`var bearing: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)

Get the bearing, in degrees.
Bearing is the horizontal direction of travel of this device, and is not related to the device orientation. It is guaranteed to be in the range (0.0, 360.0] if the device has a bearing.
If this location does not have a bearing then null is returned.

