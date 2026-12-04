# Declarative Data Layer (Schema v8)

**Module**: `ui:renderer-data` | **Artifact**: `com.ribads.synapse:ui-renderer-data`
**Package**: `com.ribads.synapse.ui.renderer.data` (models in `com.ribads.synapse.ui.renderer.schema`)

```kotlin
commonMain.dependencies {
    implementation("com.ribads.synapse:ui-renderer-data:<version>")
}
```

Depends only on `ui:renderer-core` (pure Kotlin, no Compose). Without a `DataSchema`, there is no store and every `dataSource` binds to an empty list.

---

## DataSchema

```kotlin
@Serializable
data class DataSchema(
    val fields: Map<String, DataField> = emptyMap(),
    val collections: Map<String, DataCollection> = emptyMap(),
    val mutations: Map<String, DataMutation> = emptyMap(),
    val conditions: Map<String, DataExpr> = emptyMap(),
    val operations: Map<String, DataOperation> = emptyMap(),
)
```

---

## DataField

```kotlin
@Serializable
data class DataField(
    val type: DataFieldType,
    val default: JsonElement? = null,   // primitives, null, or JSON string array for stringList
    val computed: DataExpr? = null,     // reactive expression derived from fields/collections/clock
    val persist: Boolean = true,        // false: transient; starts from default on each launch
)

@Serializable
enum class DataFieldType { string, long, double, boolean, stringList }
```

- Mark search text, open-tray flags, and dialog state `"persist": false`.
- **Native `stringList`**: stored as `List<String>` in the `stringList` state lane, defaults accept JSON arrays (`["work", "home"]`), works directly with multi-select `ChipGroup`, `contains` (element membership), and `isEmpty`/`notEmpty`.

```json
"fields": {
  "search": { "type": "string", "default": "", "persist": false },
  "selected_tags": { "type": "stringList", "default": ["work"], "persist": false },
  "total_open": {
    "type": "long",
    "computed": {
      "type": "count",
      "collection": "tasks",
      "where": { "type": "eq", "left": { "type": "item", "path": "done" }, "right": false }
    }
  }
}
```

---

## DataCollection

```kotlin
@Serializable
data class DataCollection(
    val schema: Map<String, DataFieldType> = emptyMap(),
    @Serializable(with = OrderByListSerializer::class)
    val orderBy: List<DataOrderBy> = emptyList(),            // JSON accepts single object OR array
    val initialData: List<Map<String, JsonElement>> = emptyList(),
    val computed: Map<String, DataExpr> = emptyMap(),        // per-record derived columns
)

@Serializable
data class DataOrderBy(
    val field: String,
    val direction: SortDirection = SortDirection.asc,
    val nullsLast: Boolean = false,
    val caseInsensitive: Boolean = false,
)

@Serializable
enum class SortDirection { asc, desc }
```

### Column coercion & IDs

- Every write (`insert`, `update`, `updateWhere`, `renderer:setItemField:`, `replaceCollection`, `appendToCollection`, `initialData`, hydration) coerces values to `schema`'s `DataFieldType`:
  - `string` / undeclared: stringified text.
  - `stringList`: native `List<String>` (accepts JSON string arrays, collections, or comma-separated text).
  - `long`: whole number (truncated number or integer string); blank/null clears to `null`.
  - `double`: finite number or numeric string; blank/null clears to `null`.
  - `boolean`: boolean or strict `"true"`/`"false"`.
- Missing/invalid `id` is auto-generated: `max + 1` for `"id": "long"`, random UUID otherwise. `id` is immutable on update.
- `orderBy` accepts a single `DataOrderBy` object OR an array of `DataOrderBy` objects for multi-column sorting (`nullsLast` pushes nulls after non-nulls; `caseInsensitive` compares strings ignoring case).
- `computed` columns are derived in topological order using `DataExpr`: they can read the record's own columns (`{"type": "item", "path": "..."}`), screen fields (`{"type": "field", "name": "..."}`), other collections via aggregates or `lookup`, and clock functions. Computed columns are never written or persisted.

```json
"tasks": {
  "schema": { "id": "long", "title": "string", "category_id": "string", "tags": "stringList", "due": "long", "done": "boolean" },
  "orderBy": [
    { "field": "done", "direction": "asc" },
    { "field": "due", "direction": "asc", "nullsLast": true }
  ],
  "computed": {
    "days_left": { "type": "daysUntil", "date": { "type": "item", "path": "due" } },
    "category_name": {
      "type": "lookup", "collection": "categories", "field": "name",
      "match": { "column": "id", "on": "category_id" }
    }
  },
  "initialData": [
    { "id": 1, "title": "Review PR", "category_id": "eng", "tags": ["code", "urgent"], "done": false }
  ]
}
```

---

## Unified `DataExpr`

Replaces v7 `DataCondition`, `ComputedField`, `RecordComputed`, and `DataValueRef` with one composable expression tree.

- **Bare literal shorthand**: Any JSON string, number, boolean, `null`, or `string[]` is a `DataExpr.Literal` directly — emit `"open"`, `42`, `true`, `null`, `["a", "b"]` instead of wrapping in `{"type": "literal", "value": ...}`.
- **Typed object discriminator**: `"type": "<op>"`.
- **Truthiness**: `null` → `false`, `Boolean` → itself, number → finite and `!= 0`, string → non-blank and not `"false"` (ignore case) or `"0"`, collection → non-empty, else `true`.
- **Named conditions (`data.conditions`)**: Can read `field`, `record`, collections, clock, AND `item` (evaluated per-row when used inside an `itemTemplate`).

### Sources & Literals

| `"type"` | Fields | Resolves to |
|----------|--------|-------------|
| *(bare)* | primitive, `null`, or `string[]` | Literal value (`DataExpr.Literal`) |
| `literal` | `value: JsonElement` | Explicit literal (for JSON objects or explicit wrapping) |
| `field` | `name: String` | Value of declared field |
| `item` | `path: String` | Column of current row or candidate record (`filter`, `where`, `computed`, `when`, `actionArgs`, `updateWhere`/`deleteWhere`, row-scoped `conditions`) |
| `record` | `path: String` | Column of the current page's bound `record` |
| `param` | `name: String` | Argument from `actionArgs`/`clickActionArgs`/`runMutation.args`/`runOperation.args`, falling back to the triggering row's item context (`triggerItemContext`) |
| `insertedId` | *(none)* | ID generated/inserted by the enclosing `insert` mutation, inside its `then` effects (`null` if skipped by `unique`) |
| `now` | *(none)* | Current epoch ms (one consistent clock reading per mutation run) |
| `uuid` | *(none)* | Random UUID string |

### Math

| `"type"` | Fields | Behavior |
|----------|--------|----------|
| `add`, `mul` | `operands: List<DataExpr>` | Sum / product (`Long` if all whole, else `Double`; `null` if empty) |
| `sub` | `left: DataExpr`, `right: DataExpr` | `left - right` |
| `div` | `left: DataExpr`, `right: DataExpr` | `left / right` as `Double` (`0.0` when denominator is `0`) |
| `min`, `max` | `operands: List<DataExpr>` | Scalar minimum / maximum (`null` if none numeric) |
| `clamp` | `value: DataExpr`, `min: DataExpr`, `max: DataExpr` | Clamps `value` to `[min, max]` |
| `abs` | `value: DataExpr` | Absolute value |
| `round` | `value: DataExpr`, `places: Int = 0` | Rounds to `places` (`0` → `Long`, `1..15` → `Double`) |

### Comparison & Logic

| `"type"` | Fields | Behavior |
|----------|--------|----------|
| `eq`, `neq` | `left: DataExpr`, `right: DataExpr` | Equality / inequality (numeric, boolean, list, string) |
| `gt`, `gte`, `lt`, `lte` | `left: DataExpr`, `right: DataExpr` | Ordered comparison (numbers, epoch ms, or strings) |
| `and`, `or` | `operands: List<DataExpr>` | Logical conjunction / disjunction |
| `not` | `operand: DataExpr` | Logical negation |
| `if` | `condition: DataExpr`, `then: DataExpr`, `else: DataExpr?` | Conditional value (`null` when false and `else` omitted) |

### Strings, Lists & Nullability

| `"type"` | Fields | Behavior |
|----------|--------|----------|
| `isEmpty`, `notEmpty` | `value: DataExpr` | `isEmpty`: `null`, blank string, or empty list/map |
| `contains` | `text: DataExpr`, `needle: DataExpr` | On `stringList`/collection: element membership; on string: case-insensitive substring |
| `startsWith` | `text: DataExpr`, `prefix: DataExpr` | Case-insensitive prefix check |
| `concat` | `parts: List<DataExpr>` | Joins non-null stringified parts |
| `coalesce` | `operands: List<DataExpr>` | First non-null operand |

### Dates & Time

All calendar operations use local time zone; weeks start Monday (`CalendarUnit`: `day`, `week`, `month`, `year`).

| `"type"` | Fields | Behavior |
|----------|--------|----------|
| `dateOffset` | `from: DataExpr`, `years/months/weeks/days/hours/minutes: Int = 0`, `times: DataExpr?` | Shifts `from` by each unit multiplied by `times` (default `1`) |
| `startOf` | `from: DataExpr`, `unit: CalendarUnit` | Start instant (epoch ms) of `unit` containing `from` |
| `daysUntil`, `daysSince` | `date: DataExpr` | Calendar days from today to `date` (`daysUntil`: tomorrow = `1`), or `date` to today |
| `dateInPeriod` | `date: DataExpr`, `period: CalendarUnit`, `offset: Int = 0` | `true` if `date` falls in period `offset` from current (`0` = current, `-1` = previous) |
| `dateInLast`, `dateWithin` | `date: DataExpr`, `days: Int` | Within `[now - days, now]` or `[now, now + days]` |
| `isToday` | `date: DataExpr` | `true` if `date` is on today's local calendar day |
| `periodProgress` | `period: CalendarUnit` | `0.0..<1.0` fraction elapsed through current period |

### Collection Queries & Foreign-Key Lookup

`RecordMatch(column: String = "id", on: String = "id")` joins rows of `collection` whose `column` equals the current `item[on]`.

| `"type"` | Fields | Behavior |
|----------|--------|----------|
| `count` | `collection`, `where: DataExpr?`, `match: RecordMatch?` | Matching record count (`Long`) |
| `sum` | `collection`, `field`, `where?`, `match?` | Sum of `field` (`0` when none) |
| `avg` | `collection`, `field`, `where?`, `match?` | Average of `field` (`Double?`, `null` when none) |
| `minIn`, `maxIn` | `collection`, `field`, `where?`, `match?` | Min / max of `field` (`null` when none) |
| `exists` | `collection`, `where?`, `match?` | `true` if any matching record exists |
| `streak` | `collection`, `dateField`, `period: CalendarUnit`, `match?`, `where?` | Consecutive `period`s holding a record |
| `lookup` | `collection`, `field`, `match: RecordMatch = { "column": "id", "on": "id" }` | Foreign-key lookup: returns `field` from first row in `collection` matching `item[match.on]` (O(1) indexed when `column == "id"`) |

---

## DataMutation (discriminator `"type"`)

Triggered by `"actionId": "mutation:<name>"`. Every variant supports optional `"then": List<DataEffect>` and `"confirm": UIConfirmation?`. Runs atomically inside one `ReactiveDataStore.batch` (with automatic rollback on failure) and one shared clock reading.

| `"type"` | Key Fields | Notes |
|----------|------------|-------|
| `insert` | `collection`, `record: Map<String, DataExpr> = {}`, `unique: List<String> = []`, `then`, `confirm` | Skips insert if `unique` columns match an existing row. Exposes `{"type": "insertedId"}` to `then` (`null` if skipped). |
| `delete` | `collection`, `id: DataExpr`, `then`, `confirm` | Deletes matching record(s) |
| `update` | `collection`, `id: DataExpr`, `values: Map<String, DataExpr> = {}`, `then`, `confirm` | Updates matching record(s) (`id` is immutable) |
| `deleteWhere` | `collection`, `where: DataExpr`, `then`, `confirm` | Inside `where`: `item` = candidate record; `param` = explicit `args` or triggering parent row |
| `updateWhere` | `collection`, `where: DataExpr`, `values: Map<String, DataExpr> = {}`, `then`, `confirm` | Inside `where`/`values`: `item` = candidate record; `param` = explicit `args` or triggering parent row |
| `trigger` | `then`, `confirm` | Effects-only mutation |

---

## DataEffect (discriminator `"type"`)

| `"type"` | Key Fields | Behavior |
|----------|------------|----------|
| `setField` | `field: String`, `value: DataExpr` | Evaluates `value` (bare literal or expression) and writes coerced value to `field` |
| `clearFields` | `fields: List<String>` | Resets fields to schema defaults (skips computed fields) |
| `incrementField` | `field: String`, `by: DataExpr` | Adds resolved `by` (e.g. `1`, `-1`, or `{"type": "param", "name": "step"}`) to `long`/`double` field |
| `setSort` | `collection: String`, `field: String?`, `direction: SortDirection = asc`, `orderBy: DataOrderBy \| List<DataOrderBy> = []` | Updates and persists sort order (`orderBy` takes precedence over `field`/`direction`) |
| `navigate` | `page: String`, `record: DataExpr?` | Navigates to `page` (optionally opening on `RecordId.of(record)`) |
| `back` | *(none)* | Pops current page |
| `runMutation` | `mutation: String`, `args: Map<String, DataExpr> = {}` | Runs another mutation in the same batch; passes resolved `args` as `param` |
| `runOperation` | `operation: String`, `args: Map<String, DataExpr> = {}` | Queues a host operation after the batch settles; passes resolved `args` as `param` |
| `if` | `condition: DataExpr`, `then: List<DataEffect> = []`, `else: List<DataEffect> = []` | Executes `then` or `else` effects based on `condition` |
| `showToast` | `message: String` (templates), `intent: UITextIntent?` | Resolves `{{...}}` templates and emits `ToastMessage` to the host |

---

## DataOperation

Triggered by `"actionId": "operation:<name>"` or a `runOperation` effect.

```kotlin
@Serializable
data class DataOperation(
    val input: Map<String, DataExpr> = emptyMap(),       // may read field, item, record, param, etc.
    val pendingField: String? = null,                    // transient boolean, true while running
    val failureField: String? = null,                    // transient string, receives Failure.code
    val result: DataOperationResult? = null,             // replaceCollection | setFields | appendToCollection
    val onSuccess: List<DataEffect> = emptyList(),
    val onFailure: List<DataEffect> = emptyList(),
    val concurrency: OperationConcurrency = OperationConcurrency.dropWhileRunning, // or replace
)
```

`DataOperationResult` (`"type"`):
- `replaceCollection`: `collection: String`
- `setFields`: `fields: Map<String, String>` (target field → returned record key; resets to default if no records returned)
- `appendToCollection`: `collection: String`, `values: Map<String, DataExpr> = {}` (computed defaults merged under each returned record)

---

## Unsupported Types

Unknown `"type"` values decode to typed `Unsupported` fallbacks instead of crashing:

| Variant | Runtime Behavior |
|---------|------------------|
| `DataExpr.Unsupported` | Compiles with `hasUnsupported = true`; evaluates to `null` / `false` (even under `not`) |
| `DataMutation.Unsupported` | No-op; `then` effects are dropped |
| `DataEffect.Unsupported` | Skipped; subsequent effects still run |
| `DataOperationResult.Unsupported` | Returned records discarded; effects still run |

---

## Runtime Classes (`com.ribads.synapse.ui.renderer.data`)

### ReactiveDataStore

Implements `RendererStateHolder`, `CollectionProvider`, and `ConditionEvaluator` (all `Signal<T>`-based):

```kotlin
class ReactiveDataStore(
    val schema: DataSchema,
    persistence: DataPersistence = DataPersistence.NoOp,
    scope: String = "default",
    diagnostics: RenderDiagnostics = RenderDiagnostics.NoOp,
) : RendererStateHolder, CollectionProvider, ConditionEvaluator {
    companion object {
        // Hydrates persistence on ioDispatcher before constructing on mainDispatcher
        suspend fun open(
            schema: DataSchema,
            persistence: DataPersistence = DataPersistence.NoOp,
            scope: String = "default",
            diagnostics: RenderDiagnostics = RenderDiagnostics.NoOp,
            ioDispatcher: CoroutineDispatcher = ...,
            mainDispatcher: CoroutineDispatcher = ...,
        ): ReactiveDataStore
    }

    fun insertRecord(collectionName: String, record: DataRecord)
    fun replaceCollection(collectionName: String, records: List<DataRecord>)
    fun deleteRecord(collectionName: String, recordId: Any?)
    fun updateRecord(collectionName: String, recordId: Any?, values: Map<String, Any?>)
    fun collectionSize(name: String): Int
    fun readField(name: String): Any?
    fun resetField(name: String)
    fun setSortOrder(collection: String, field: String, direction: SortDirection)
    fun setSortOrder(collection: String, orderBy: List<DataOrderBy>)

    // Atomic batch with rollback journal on exception; settles recompute, signals, and persistence once
    fun <R> batch(block: ReactiveDataStore.() -> R): R

    suspend fun flush(): Boolean
    fun close()
    fun dispose()
}
```

### MutationExecutor, OperationExecutor, PageOperations & renderedPageActionHandler

```kotlin
class MutationExecutor(store: ReactiveDataStore, schema: DataSchema) {
    fun confirmationFor(name: String): UIConfirmation?
    fun execute(
        name: String,
        itemContext: DataRecord? = null,
        pageRecord: PageRecord? = null,
        args: Map<String, Any?> = emptyMap(),
    ): MutationResult
    fun setItemField(itemContext: DataRecord?, field: String, value: Any?)
}

data class ToastMessage(val message: String, val intent: UITextIntent? = null)
data class OperationTrigger(val name: String, val args: Map<String, Any?> = emptyMap())
data class PageDestination(val page: String, val record: RecordId? = null)

data class MutationResult(
    val navigateTo: List<PageDestination> = emptyList(),
    val navigateBack: Boolean = false,
    val toasts: List<ToastMessage> = emptyList(),
    val operationsToRun: List<OperationTrigger> = emptyList(),
)

class OperationExecutor(store: ReactiveDataStore, handler: OperationHandler, diagnostics: RenderDiagnostics) {
    suspend fun execute(
        name: String,
        itemContext: DataRecord? = null,
        pageRecord: PageRecord? = null,
        args: Map<String, Any?> = emptyMap(),
    ): MutationResult
}

class PageOperations(executor: OperationExecutor) {
    fun launch(
        name: String,
        itemContext: DataRecord?,
        pageRecord: PageRecord?,
        args: Map<String, Any?> = emptyMap(),
        onSettled: (MutationResult) -> Unit,
    )
    fun cancel()
}

fun renderedPageActionHandler(
    fallback: ActionHandler,
    mutationExecutor: MutationExecutor?,
    operations: PageOperations? = null,
    pageRecord: PageRecord? = null,
    recordCollectionOf: (pageId: String) -> String?,
    navigateToPage: (pageId: String, record: RecordId?) -> Unit,
    navigateBack: () -> Unit,
    onToast: ((ToastMessage) -> Unit)? = null,
    onConfirm: ((confirmation: UIConfirmation, itemContext: DataRecord?, onConfirmed: () -> Unit) -> Unit)? = null,
): ActionHandler
```

### DataPersistence

```kotlin
interface DataPersistence {
    fun save(scope: String, changes: DataChanges)
    fun loadFields(scope: String): Map<String, Any?>
    fun loadCollection(scope: String, collectionName: String): List<DataRecord>?  // null = never persisted (seeds initialData)
    fun clear(scope: String)
    companion object { val NoOp: DataPersistence }
}

data class DataChanges(
    val fields: Map<String, Any?> = emptyMap(),
    val collections: Map<String, CollectionChange> = emptyMap(),
)

sealed interface CollectionChange {
    val records: List<DataRecord>
    data class Replaced(override val records: List<DataRecord>) : CollectionChange
    data class Edited(override val records: List<DataRecord>, val upserted: List<DataRecord>, val deletedIds: Set<Any?>) : CollectionChange
}
```
