[core](../../index.md) / [at.specure.util](../index.md) / [PreferenceLiveData](./index.md)

# PreferenceLiveData

`abstract class PreferenceLiveData<T> : MutableLiveData<T>, `[`OnSharedPreferenceChangeListener`](https://developer.android.com/reference/android/content/SharedPreferences/OnSharedPreferenceChangeListener.html)

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `PreferenceLiveData(preferences: `[`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html)`, key: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, defaultValue: T?)` |

### Properties

| Name | Summary |
|---|---|
| [preferences](preferences.md) | `val preferences: `[`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html) |

### Functions

| Name | Summary |
|---|---|
| [onActive](on-active.md) | `open fun onActive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onInactive](on-inactive.md) | `open fun onInactive(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onSharedPreferenceChanged](on-shared-preference-changed.md) | `open fun onSharedPreferenceChanged(sharedPreferences: `[`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html)`?, key: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [readValue](read-value.md) | `abstract fun readValue(key: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, defaultValue: T?): T?` |

### Inheritors

| Name | Summary |
|---|---|
| [StringPreferenceLiveData](../-string-preference-live-data/index.md) | `class StringPreferenceLiveData : `[`PreferenceLiveData`](./index.md)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`>` |
| [StringSetPreferenceLiveData](../-string-set-preference-live-data/index.md) | `class StringSetPreferenceLiveData : `[`PreferenceLiveData`](./index.md)`<`[`Set`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`>?>` |
