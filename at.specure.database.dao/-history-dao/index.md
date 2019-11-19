[core](../../index.md) / [at.specure.database.dao](../index.md) / [HistoryDao](./index.md)

# HistoryDao

`interface HistoryDao`

### Functions

| Name | Summary |
|---|---|
| [deleteAll](delete-all.md) | `abstract suspend fun deleteAll(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [getHistoryItems](get-history-items.md) | `abstract fun getHistoryItems(): MutableLiveData<`[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`History`](../../at.specure.database.entity/-history/index.md)`>>` |
| [insert](insert.md) | `abstract suspend fun insert(history: `[`History`](../../at.specure.database.entity/-history/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
