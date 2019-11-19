[core](../../index.md) / [at.specure.repository](../index.md) / [HistoryRepositoryImpl](./index.md)

# HistoryRepositoryImpl

`class HistoryRepositoryImpl : `[`HistoryRepository`](../-history-repository/index.md)

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `HistoryRepositoryImpl(historyDao: `[`HistoryDao`](../../at.specure.database.dao/-history-dao/index.md)`)` |

### Functions

| Name | Summary |
|---|---|
| [getHistoryItems](get-history-items.md) | `fun getHistoryItems(): MutableLiveData<`[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`History`](../../at.specure.database.entity/-history/index.md)`>>` |
| [saveHistoryItems](save-history-items.md) | `suspend fun saveHistoryItems(historyItems: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`History`](../../at.specure.database.entity/-history/index.md)`>): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
