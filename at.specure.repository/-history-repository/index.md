[core](../../index.md) / [at.specure.repository](../index.md) / [HistoryRepository](./index.md)

# HistoryRepository

`interface HistoryRepository`

### Functions

| Name | Summary |
|---|---|
| [getHistoryItems](get-history-items.md) | `abstract fun getHistoryItems(): MutableLiveData<`[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`History`](../../at.specure.database.entity/-history/index.md)`>>` |
| [saveHistoryItems](save-history-items.md) | `abstract suspend fun saveHistoryItems(historyItems: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`History`](../../at.specure.database.entity/-history/index.md)`>): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Inheritors

| Name | Summary |
|---|---|
| [HistoryRepositoryImpl](../-history-repository-impl/index.md) | `class HistoryRepositoryImpl : `[`HistoryRepository`](./index.md) |
