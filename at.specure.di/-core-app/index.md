[core](../../index.md) / [at.specure.di](../index.md) / [CoreApp](./index.md)

# CoreApp

`abstract class CoreApp : `[`Application`](https://developer.android.com/reference/android/app/Application.html)

Basic application class that should be extended in module that uses core library
This class contains links to the core module that allows to inject it in components.

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | Basic application class that should be extended in module that uses core library This class contains links to the core module that allows to inject it in components.`CoreApp()` |

### Properties

| Name | Summary |
|---|---|
| [coreComponent](core-component.md) | `abstract val coreComponent: `[`CoreComponent`](../-core-component/index.md) |

### Functions

| Name | Summary |
|---|---|
| [onCreate](on-create.md) | `open fun onCreate(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Companion Object Properties

| Name | Summary |
|---|---|
| [component](component.md) | `val component: `[`CoreComponent`](../-core-component/index.md) |
