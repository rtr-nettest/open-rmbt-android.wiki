[core](../../index.md) / [at.specure.location](../index.md) / [LocationInfo](index.md) / [elapsedRealtimeNanos](./elapsed-realtime-nanos.md)

# elapsedRealtimeNanos

`var elapsedRealtimeNanos: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

Return the time of this fix, in elapsed real-time since system boot.
This value can be reliably compared to SystemClock.elapsedRealtimeNanos(), to calculate the age of a fix and to compare Location fixes.
This is reliable because elapsed real-time is guaranteed monotonic for each system boot and continues to increment even when the system
is in deep sleep (unlike getTime().

