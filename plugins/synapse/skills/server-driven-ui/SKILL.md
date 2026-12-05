---
name: server-driven-ui
description: Use when implementing server-driven UI, rendering UI from JSON schemas (Synapse Schema v8), dynamic screens from backend responses, or building a JSON-to-Compose rendering pipeline in a KMP project. This is the Synapse Renderer framework.
user-invocable: true
---

# ui:renderer: Server-Driven UI (Schema v8)

**Module**: `ui:renderer` | **Artifact**: `com.ribads.synapse:ui-renderer` | **Schema Version**: `8` (`SynapseSchemaVersion.CURRENT = 8`)
**Packages**: 11 packages under `com.ribads.synapse.ui.renderer`; see [Imports](#imports)

```kotlin
commonMain.dependencies {
    implementation("com.ribads.synapse:ui-renderer:<version>")
}
```

Every release is on Synapse's Maven repository, `https://maven.ribads.com`; Maven Central has major releases only. Declare it in `settings.gradle.kts` as an `exclusiveContent` repository filtered to `com.ribads.synapse`, and read the latest version from `https://maven.ribads.com/com/ribads/synapse/<artifact>/maven-metadata.xml`.

Depends on `ui:renderer-core`, `ui:element`, and `ui:component`.

### ui:renderer-core

**Artifact**: `com.ribads.synapse:ui-renderer-core` | Targets: Android (via JVM), iOS, JVM, wasmJs

The engine-neutral half: v8 schema models, `DataExpr` compiler/evaluator, `$components`/`$styles`/`$options` expander, static `UIScreen.validate()` checker, `Signal<T>` state contracts, actions, templating, Markdown parser, resolved theme, JSON Schema generator, and diagnostics, with no Compose dependency. `ui:renderer` exposes it via `api`; depend on `ui:renderer-core` directly when validating or generating schemas on a server or tool.

```kotlin
implementation("com.ribads.synapse:ui-renderer-core:<version>")
```

---

## Schema v8 Authoring Rules (Must Follow)

Schema v8 is a **clean break** — v1–v7 legacy aliases and deprecated types are removed. Always emit canonical, token-efficient v8 JSON:

1. **Unified `Button` only**: Use `{"type": "Button", "variant": "Primary"|"Outline"|"Ghost", "size": "Default"|"Small", "icon": "...", "enabledWhen": ..., "loadingWhen": ..., "confirm": ...}`. NEVER emit `PrimaryButton`, `OutlineButton`, `SmallButton`, or `SmallOutlineButton`.
2. **Compact `UIDimension` only**: Emit a non-negative number (`16`, `200`), `"fill"`, or `"wrap"` for `width` and `height`. NEVER emit `{"type": "fixed", "dp": ...}`, `{"type": "fill"}`, or `{"type": "wrap"}`.
3. **Unified `DataExpr` everywhere**: Use `"type"`-discriminated `DataExpr` objects AND **bare literals** (`"open"`, `42`, `true`, `null`, `["a", "b"]`) for `when`, `filter`, `conditions`, `computed`, `enabledWhen`, `loadingWhen`, `conditionalFormats`, mutations, effects, `actionArgs`, and operation inputs. NEVER emit `DataCondition` forms (`fieldNotEmpty`, `isTrue`, `equals`, `fieldRef`), `ComputedField`, `RecordComputed` (`countOf`, `sumOf`), `DataValueRef` (`itemRef`, `recordRef`, `timestamp`, `literal` wrappers for primitives), or `setFieldFromRef`.
4. **Unified `children` property**: `Scaffold`, `Tray`, `Expandable`, and `UITab` all use `"children"` (NEVER `"content"`).
5. **`Card` defaults to vertical `Column`**: Do NOT wrap a `Card`'s children in a redundant `Column`. Set `"spacing"` directly on `Card` (use `"layout": "Stack"` only when layering overlays).
6. **Correct field & enum names**:
   - `Icon` uses `"icon"` (NEVER `"name"`).
   - `UITextIntent` is `Warning`, `Emphasis`, `Success`, `Error` (NEVER `"Caution"`).
   - Inputs use `"bind"` and `"onChangeActionId"` (NEVER `"stateKey"` or `"onValueChangeActionId"`/`"onToggleActionId"`/etc.).
7. **Inline `when` & reuse**:
   - Use base `"when": <DataExpr>` directly on any node to conditionally show/hide it (use `Conditional` only when you need an `elseNode` branch).
   - Factor repeated UI into `"$components"` (`Use` + `Slot` + `{{$props.*}}`), repeated modifiers into `"$styles"` (`styleRef`), and repeated option lists into `"$options"` (`optionsRef`).
   - Use `"confirm": { "title": "..." }` on `Button` or `DataMutation`, and `{"type": "showToast", "message": "..."}` in effects instead of hand-rolling boilerplate dialogs/banners.
8. **Version gating**: Set `"requires": { "minSchemaVersion": 8 }` when targeting v8 screens.

---

## Imports

Import each type from its exact package below.

| Package | Types |
|---|---|
| `com.ribads.synapse.ui.renderer.action` | `ActionDispatcher`, `ActionHandler`, `ActionPayload`, `OperationHandler`, `OperationOutcome`, `bridgedActionHandler`, `onAction` |
| `com.ribads.synapse.ui.renderer.capability` | `IncompatibilityReason`, `RendererCapabilities`, `SchemaElementKind`, `ScreenCompatibility`, `SynapseSchemaVersion`, `compatibilityWith` |
| `com.ribads.synapse.ui.renderer.data` | `CollectionChange`, `DataChanges`, `DataPersistence`, `MutationExecutor`, `MutationResult`, `OperationExecutor`, `OperationTrigger`, `PageDestination`, `PageOperations`, `ReactiveDataStore`, `SchemaLimits`, `SchemaProblem`, `ToastMessage`, `renderedPageActionHandler`, `validate` |
| `com.ribads.synapse.ui.renderer.diagnostics` | `RenderDiagnostics`, `RenderPassSummary`, `callbackRenderDiagnostics`, `children`, `forEachChild`, `reportNodeRenderError`, `summarizeTree` |
| `com.ribads.synapse.ui.renderer.engine` | `ACTION_ARGS_PAYLOAD_KEY`, `BoundRecordGroups`, `BoundRecords`, `CollectionProvider`, `CompiledExpr`, `CompiledTemplate`, `ConditionEvaluator`, `DataRecord`, `DataRecordView`, `ExprContext`, `ITEM_COLLECTION_KEY`, `ITEM_CONTEXT_PAYLOAD_KEY`, `ITEM_INDEX_KEY`, `LocalRendererTextFieldStyle`, `MediaProvider`, `NodeRenderer`, `NodeRendererRegistry`, `PageRecord`, `RecordFieldKey`, `RecordId`, `RecordSource`, `RendererCalendar`, `RendererClock`, `RenderNode`, `SynapseRenderer`, `TemplateEngine`, `boundRecords`, `committedValue`, `compile`, `currentRecord`, `dispatchWithRecord`, `effectiveTextFormat`, `evalExprValue`, `exprAsBoolean`, `exprDepth`, `exprValuesEqual`, `hasConditionalFormat`, `inCollection`, `inRow`, `narrowRecords`, `pageAwareFieldReader`, `recordFieldReader`, `rowKeys`, `watchBoundRecords`, `watchCondition`, `watchEffectiveTextFormat`, `watchExprBoolean`, `watchPageRecord`, `watchTemplateInputs`, `withItemField`, `withRowIndex` |
| `com.ribads.synapse.ui.renderer.markdown` | `InlineSpan`, `InlineStyle`, `MarkdownBlock`, `MarkdownParser` |
| `com.ribads.synapse.ui.renderer.navigation` | `DEFAULT_MAX_COMPONENT_DEPTH`, `InMemorySchemaStore`, `ParseBound`, `ParseLimits`, `PersistedState`, `PersistentRendererStateHolder`, `RenderedPageAction`, `RenderedPageConfig`, `RenderedPageKey`, `RenderedRoutesBuilder`, `SchemaStore`, `ScreenNavigationHost`, `ScreenNavigationState`, `ScreenNavigator`, `ScreenParseResult`, `ScreenRequirements`, `StatePersistence`, `UIComponentDef`, `UINavigationTab`, `UIPage`, `UIScreen`, `UIScreenNavigation`, `expand`, `load`, `navigateToRenderedPage`, `parseUIScreen`, `rememberScreenNavigator`, `renderedEntries`, `renderedEntry`, `rendererNavigationSerializers`, `toUIScreen`, `uiScreenJsonSchema` |
| `com.ribads.synapse.ui.renderer.schema` | `CalendarUnit`, `containsUnsupported`, `DataCollection`, `DataEffect`, `DataExpr`, `DataField`, `DataFieldType`, `DataMutation`, `DataOperation`, `DataOperationResult`, `DataOrderBy`, `DataSchema`, `DEFAULT_REPEAT_OPTIONS`, `OperationConcurrency`, `parseUINode`, `RecordMatch`, `SchemaParseResult`, `schemaType`, `SortDirection`, `toUINode`, `toUINodes`, `UIAlignment`, `UIArrangement`, `UIBoardColumn`, `UIButtonSize`, `UIButtonState`, `UIButtonVariant`, `UICardLayout`, `UIChartEntry`, `UIChartSeries`, `UIConditionalTextFormat`, `UIConfirmation`, `UIContentScale`, `UIDimension`, `UIGradient`, `UIIcon`, `UIIconContainer`, `UIModifier`, `UINavBarAction`, `UINavBarLeadingIcon`, `UINode`, `uiNodeJsonSchema`, `UIOrientation`, `UIPieSlice`, `UISelectionOption`, `UISemanticRole`, `UISemantics`, `UISwipeAction`, `UITab`, `UITextFormat`, `UITextIntent`, `UITheme`, `UIThemeBorder`, `UIThemeColors`, `UIThemeCorners`, `UIThemeElement`, `UIThemeElementInteractive`, `UIThemeIntentPalette`, `UIThemeIntents`, `UIThemeNeutral`, `UIThemeShadow`, `UIThemeShape`, `UIThemeSpacing`, `UIThemeSurface`, `UIThemeSurfaceInteractive`, `UIThemeTextStyle`, `UIThemeTypography`, `UITypographyToken`, `UIVisibility` |
| `com.ribads.synapse.ui.renderer.state` | `InMemoryRendererStateHolder`, `MutableSignal`, `RendererStateHolder`, `Signal`, `StateLane`, `Subscription`, `SubscriptionBag`, `WatchHandle`, `constantSignal`, `watchBoolean`, `watchDouble`, `watchLong`, `watchRevision`, `watchString` |
| `com.ribads.synapse.ui.renderer.theme` | `FontFace`, `FontFamilySpec`, `FontResolver`, `RenderedThemeMerge`, `ResolvedShape`, `ResolvedTheme`, `WithRenderedTheme`, `parseHexArgb`, `resolve` |
| `com.ribads.synapse.ui.renderer.validation` | `ValidationCode`, `ValidationIssue`, `ValidationSeverity`, `validate` |

---

## Quick Start

```kotlin
// Deserialize a screen, validate it, and expand $components / $styles / $options
val screen: UIScreen = jsonString.toUIScreen()
val issues: List<ValidationIssue> = screen.validate()
val expanded: UIScreen = screen.expand() // SchemaStore.load(screen) expands automatically

// Or standalone node
val root: UINode = nodeJson.toUINode()

@Composable
fun MyScreen(root: UINode) {
    SynapseRenderer(
        root = root,
        actionHandler = ActionHandler { actionId, payload ->
            when (actionId) {
                "submit" -> viewModel.submit(payload)
                "navigate_back" -> navigator.pop()
            }
        },
    )
}
```

---

## SynapseRenderer

```kotlin
@Composable
fun SynapseRenderer(
    root: UINode,
    actionHandler: ActionHandler,
    stateHolder: RendererStateHolder = remember { RendererStateHolder() },
    registry: NodeRendererRegistry = remember { NodeRendererRegistry.defaults() },
    conditionEvaluator: ConditionEvaluator = ConditionEvaluator.AlwaysFalse,
    collectionProvider: CollectionProvider = CollectionProvider.Empty,
    mediaProvider: MediaProvider = MediaProvider.NoOp,
    diagnostics: RenderDiagnostics = RenderDiagnostics.NoOp,
)

@Composable
fun SynapseRenderer(
    nodes: List<UINode>,
    actionHandler: ActionHandler,
    stateHolder: RendererStateHolder = remember { RendererStateHolder() },
    registry: NodeRendererRegistry = remember { NodeRendererRegistry.defaults() },
    conditionEvaluator: ConditionEvaluator = ConditionEvaluator.AlwaysFalse,
    collectionProvider: CollectionProvider = CollectionProvider.Empty,
    mediaProvider: MediaProvider = MediaProvider.NoOp,
    diagnostics: RenderDiagnostics = RenderDiagnostics.NoOp,
)

@Composable
fun SynapseRenderer(
    page: UIPage,
    record: RecordId?,
    actionHandler: ActionHandler,
    stateHolder: RendererStateHolder = remember { RendererStateHolder() },
    registry: NodeRendererRegistry = remember { NodeRendererRegistry.defaults() },
    conditionEvaluator: ConditionEvaluator = ConditionEvaluator.AlwaysFalse,
    collectionProvider: CollectionProvider = CollectionProvider.Empty,
    mediaProvider: MediaProvider = MediaProvider.NoOp,
    diagnostics: RenderDiagnostics = RenderDiagnostics.NoOp,
)
```

- **Record pages (`page` overload)**: Renders `page.root` while `collectionProvider` holds a record in `page.record` matching `record`, and `page.whenMissing` (or nothing) otherwise. Read via `{{record.<field>}}`, `bind: "record.<field>"`, or `{"type": "record", "path": "<field>"}`.
- **Inline confirmations**: `SynapseRenderer` automatically renders a confirmation overlay when a `Button` with `confirm` is tapped (resolving `{{...}}` templates in `title`, `message`, `confirmLabel`, `cancelLabel`).
- **Custom renderers**: Register via `NodeRendererRegistry.defaults().mergeWith(NodeRendererRegistry.Builder().register(...).build())`, calling `RenderNode(child)` for children.

### Theme

```kotlin
@Composable
fun WithRenderedTheme(
    theme: UITheme?,
    fontResolver: FontResolver = FontResolver.Default,
    merge: RenderedThemeMerge = RenderedThemeMerge.Replace,
    content: @Composable () -> Unit,
)

enum class RenderedThemeMerge { Replace, ColorsOnly }
val LocalRendererTextFieldStyle: ProvidableCompositionLocal<TextFieldStyle> // Filled by default
```

See [theme-reference.md](theme-reference.md) for `brand`, `colors`, `typography`, `spacing`, `shape`, and merge rules.

---

## State, Conditions, Collections (`Signal<T>`)

All three contracts use lightweight engine-neutral `Signal<T>` (`value: T`, `subscribe((T) -> Unit): Subscription`):

```kotlin
interface RendererStateHolder {
    fun getOrPutString(key: String, initialValue: String = ""): Signal<String>
    fun putString(key: String, value: String)
    fun getString(key: String): String?
    // Same triple for Long?, Double?, Boolean, and List<String> (getOrPutStringList / putStringList / getStringList)

    fun allStringState(): Map<String, String>
    fun allLongState(): Map<String, Long?>
    fun allDoubleState(): Map<String, Double?>
    fun allBooleanState(): Map<String, Boolean>
    fun allStringListState(): Map<String, List<String>>

    val revision: Signal<Long>
    fun revisionOf(key: String): Signal<Long> = revision
    fun clear()
}

fun interface CollectionProvider {
    fun getCollection(name: String): Signal<List<DataRecord>>
    fun collectionSizeSignal(name: String): Signal<Int>
    fun recordById(collection: String, id: RecordId): DataRecord?
    companion object { val Empty: CollectionProvider }
}

fun interface ConditionEvaluator {
    fun conditionSignal(conditionKey: String): Signal<Boolean>
    fun conditionSignal(conditionKey: String, record: PageRecord?): Signal<Boolean> = conditionSignal(conditionKey)
    fun conditionSignal(conditionKey: String, record: PageRecord?, itemContext: DataRecord?): Signal<Boolean> =
        conditionSignal(conditionKey, record)
    fun evaluate(conditionKey: String): Boolean = conditionSignal(conditionKey).value
    companion object { val AlwaysFalse: ConditionEvaluator }
}

typealias DataRecord = Map<String, Any?>
```

Callback watchers (for Swift/non-Compose hosts): `watchString`, `watchLong`, `watchDouble`, `watchBoolean`, `watchRevision`, `watchPageRecord`, `watchBoundRecords`, `watchTemplateInputs`, `watchCondition`, `watchExprBoolean`, `watchEffectiveTextFormat`.

For persisted state without a `DataSchema`, use `PersistentRendererStateHolder(persistence: StatePersistence, scope: String, diagnostics)` (`flush(): Boolean`, `close()`, `dispose()`).

---

## Reuse (`$components`, `$styles`, `$options`), Expansion & Validation

### Expanding reuse definitions

```kotlin
const val DEFAULT_MAX_COMPONENT_DEPTH: Int = 16
fun UIScreen.expand(maxDepth: Int = DEFAULT_MAX_COMPONENT_DEPTH): UIScreen
```

- **`$components`**: `Map<String, UIComponentDef(params, root)>`. Instantiated by `Use(component, props, children)`.
  - Place `"{{$props.key}}"` in `String`/`String?` properties, `DataExpr` properties (`when`, `filter`, `actionArgs.*`, etc.), or nested `Use.props` (not enum/numeric fields, since `root` is decoded as a typed `UINode` before expansion).
  - `"{{$props.key}}"` as an entire JSON string property substitutes the raw `JsonElement` (preserving numbers, booleans, arrays, `DataExpr`, etc.); missing/`null` drops the property.
  - `"...{{$props.key}}..."` inside a longer string interpolates text.
  - `Slot` splices `Use.children` inline (or `firstOrNull()` in single-node slots).
  - Call-site `id`, `modifier` (`mergeOver`), `visibility`, and `when` (ANDed) merge onto the expanded root.
- **`$styles`**: `Map<String, UIModifier>`. Referenced via `modifier.styleRef` (supports chaining; local properties win via `mergeOver`).
- **`$options`**: `Map<String, List<UISelectionOption>>`. Referenced via `optionsRef` on `DropdownField`, `ChipGroup`, `RadioGroup`, and `Reminder`.
- `SchemaStore.load(screen)` automatically runs `screen.expand()`.

### Static validation (`UIScreen.validate()`)

```kotlin
// com.ribads.synapse.ui.renderer.validation
enum class ValidationSeverity { Error, Warning }
enum class ValidationCode {
    DanglingPageRef, DuplicatePageId, DanglingCollectionRef, DanglingFieldRef, DanglingColumnRef,
    DanglingConditionRef, DanglingMutationRef, DanglingOperationRef, DanglingComponentRef,
    DanglingStyleRef, DanglingOptionsRef, WriteToComputedField, WriteToComputedColumn,
    ComputedNameClash, ComponentCycle, StyleCycle, ComputedCycle, MutationCycle,
    NestedSameAxisScroll, DuplicateStaticLazyKey, OutOfRangeBound, TypeMismatch,
    UnsupportedElement, UnknownNode, LimitExceeded,
}
data class ValidationIssue(val pointer: String, val code: ValidationCode, val severity: ValidationSeverity, val message: String)

fun UIScreen.validate(limits: ParseLimits = ParseLimits.Default): List<ValidationIssue>
```

Checks raw `$components`/`$styles`/`$options` references and cycles, `DataSchema` types/cycles/targets, expands the screen, and checks the expanded tree (bounds, nested same-axis scroll without fixed size, duplicate static lazy IDs, action IDs, writable binds, `maxNodes`/`maxNodeDepth`/`maxExprDepth`).

---

## Parsing, Bounds & JSON Schema for LLMs

```kotlin
fun parseUINode(json: String): SchemaParseResult
fun parseUIScreen(json: String): ScreenParseResult
fun parseUIScreen(json: String, limits: ParseLimits): ScreenParseResult

data class ParseLimits(
    val maxLength: Int = 1_048_576,
    val maxJsonDepth: Int = 64,
    val maxNodes: Int = 5_000,
    val maxNodeDepth: Int = 32,
    val maxExprDepth: Int = 32,
)
enum class ParseBound { Length, JsonDepth, Nodes, NodeDepth, ExprDepth }

// Draft 2020-12 JSON Schemas generated from the Kotlin serializers
fun uiNodeJsonSchema(): String
fun uiScreenJsonSchema(minified: Boolean = false): String
```

- Pass `uiScreenJsonSchema(minified = true)` for compact LLM system prompts and structured-output decoders (Gemini, XGrammar, llguidance). Snapshots live at `ui/renderer-core/json-schema/ui-node.schema.json` and `ui-screen.schema.json`.
- Every object sets `additionalProperties: false`; enums are exact; property bounds (`currency` regex, hex color pattern, `opacity`/`donutFraction` 0..1, `columns` 1..12, `maxStars` 1..20, `weeks` 1..52, `limit >= 1`, `weight > 0`, non-negative dp) are enforced.
- `DataSchema.validate(limits: SchemaLimits = SchemaLimits()): List<SchemaProblem>` (`ui:renderer-data`) also checks computed graphs, mutation cycles/chain limits, cleared fields, and operation result targets.

---

## Operations & Action Handler

```kotlin
fun interface OperationHandler {
    suspend fun execute(name: String, input: ActionPayload): OperationOutcome   // never throw
}

sealed class OperationOutcome {
    data class Success(val records: List<DataRecord> = emptyList()) : OperationOutcome()
    data class Failure(val code: String) : OperationOutcome() {
        companion object { const val UNEXPECTED: String; const val UNSUPPORTED: String }
    }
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

- Mutations and operations receive `_actionArgs` as `args` (read via `{"type": "param", "name": "..."}`) and `_itemContext` as `itemContext`.
- `MutationResult` returns `navigateTo: List<PageDestination>`, `navigateBack: Boolean`, `toasts: List<ToastMessage>`, and `operationsToRun: List<OperationTrigger>` (automatically dispatched by `renderedPageActionHandler`).
- Bind operations in the feature's `ui` module and call use cases to respect `/synapse:data-boundaries`. See [examples.md](examples.md#gateway-operation-handler) for forwarding arbitrary operations through `/synapse:network`.

---

## Capabilities & Compatibility

```kotlin
object SynapseSchemaVersion { const val CURRENT: Int = 8 }

class RendererCapabilities(val operations: Set<String> = emptySet()) {
    val schemaVersion: Int
    val schemaVersionHeaderValue: String        // "X-Synapse-Schema-Version"
    val operationsHeaderValue: String           // "X-Synapse-Operations" (sorted, comma-separated)
}

@Serializable
data class ScreenRequirements(val minSchemaVersion: Int = 8, val operations: List<String> = emptyList())

fun UIScreen.compatibilityWith(capabilities: RendererCapabilities): ScreenCompatibility
enum class SchemaElementKind { Expr, Mutation, Effect, OperationResult, Dimension, Gradient, LeadingIcon }
```

Unknown `UINode` types render nothing and do not mark a screen incompatible; unknown `DataExpr`, `DataMutation`, `DataEffect`, `DataOperationResult`, `UIDimension`, `UIGradient`, and `UINavBarLeadingIcon` variants are reported as `IncompatibilityReason.UnsupportedSchemaElement`.

---

## Node Type Catalog (v8)

Type-discriminated via `"type"`. Every node supports base `id`, `modifier`, `visibility`, and inline `when: DataExpr?`.

| Category | Types |
|----------|-------|
| **Layout** | `Column`, `Row`, `FlowRow`, `Box`, `LazyColumn`, `LazyRow`, `LazyGrid`, `HorizontalPager`, `Spacer`, `Card`, `Expandable` |
| **Content** | `Text`, `MoneyText`, `Image`, `Icon`, `Skeleton`, `RichText` |
| **Buttons** | `Button` (`variant`: `Primary` / `Outline` / `Ghost`; `size`: `Default` / `Small`) |
| **Inputs** | `TextField`, `PasswordField`, `CurrencyField`, `SelectionField`, `DropdownField`, `TextArea`, `ImagePicker`, `DatePicker`, `NumberField`, `SearchBar`, `RatingInput`, `ChipGroup`, `Slider`, `Stepper`, `TimePicker`, `Timer` |
| **Toggle / Progress** | `Checkbox`, `Switch`, `RadioGroup`, `ProgressBar`, `CircularProgress` |
| **Structured** | `Divider`, `Scaffold`, `TopNavBar`, `Section`, `ListItem`, `Tray`, `TabLayout`, `ConfirmDialog`, `EmptyState` |
| **Charts** | `BarChart`, `LineChart`, `PieChart` |
| **Personal Apps** | `CalendarView`, `HabitGrid`, `SwipeRow`, `Board`, `Agenda`, `FlashcardDeck`, `Reminder`, `Assist`, `ScanField`, `ShareCard` |
| **Composition & Meta** | `Use`, `Slot`, `Conditional`, `OnAppear`, `Unknown` |

---

## Multi-Page Navigation

**Module**: `ui:renderer-navigation` | **Artifact**: `com.ribads.synapse:ui-renderer-navigation`

```kotlin
@Serializable
data class UIScreen(
    val startPage: String? = null,
    val theme: UITheme? = null,
    val data: DataSchema? = null,
    val pages: List<UIPage> = emptyList(),
    val requires: ScreenRequirements? = null,
    val navigation: UIScreenNavigation? = null,
    @SerialName("\$components") val components: Map<String, UIComponentDef> = emptyMap(),
    @SerialName("\$styles") val styles: Map<String, UIModifier> = emptyMap(),
    @SerialName("\$options") val options: Map<String, List<UISelectionOption>> = emptyMap(),
)

val store = InMemorySchemaStore().apply { load(screen) } // calls screen.expand()
renderedEntry(
    baseRoute = "app",
    schemaStore = store,
    actionHandler = handler,
    navigationDispatcher = dispatcher,
    config = RenderedPageConfig(
        dataSchema = screen.data,
        dataPersistence = persistence,
        theme = screen.theme,
        navigation = screen.navigation,
        operationHandler = opHandler,
    ),
)
```

- **Screen tabs (`navigation.tabs`)**: Top-level tab bar rendered by `ScreenNavigationHost` (Compose `BottomNavigationBar` on Android/web/iOS < 26, native UIKit `UINavigationController` / `UITabBarController` stacks on iOS 26+ when `systemBars = true`, or SwiftUI `TabView`), with an independent back stack per tab.
- **`ScreenNavigationHost` parameters**: `systemBars: Boolean = true` enables native iOS 26 Liquid Glass bars and interactive rounded-corner card swipe transitions (hosted beneath Compose overlays so host surfaces draw cleanly on top); `interceptSystemBack: Boolean = true` detaches an embedded host (such as a framed preview with `systemBars = false`) from the enclosing window's back dispatcher when set to `false`.
- **Native `TopNavBar` back elevation**: Under a stack-managed shell (`handlesBack = true`), a pushed page's `Back(actionId = "renderer:back")` elevates to `ChromeLeading.Back` (native `<` button and swipe-back), while root `Back` or any custom `Back(actionId)` elevates to `ChromeLeading.GuardedBack` (disabling blind swipe-back and dispatching the document's action).
- **`ScreenNavigator` / `ScreenNavigationState` reconciliation**: `reconcileVisibleStack(remainingKeys)` and `reconcileTabStack(tabIndex, remainingKeys)` reconcile user-initiated native pops by matching entry key prefixes.
- **Built-in prefixes**: `renderer:navigate:<pageId>`, `renderer:back`, `mutation:<name>`, `operation:<name>`, `renderer:setItemField:<field>`.

---

## Detailed Reference

- [Node Types](nodes-reference.md): all v8 node fields, defaults, data-bound options, Markdown, and template pipes
- [Modifiers & Enums](modifier-enums.md): `UIModifier`, compact `UIDimension`, `UIGradient`, `UISemantics`, `UIConfirmation`, all enums
- [Data Layer](data-layer.md): `DataSchema`, unified `DataExpr` (all 50 ops), `DataCollection`, `DataMutation`, `DataEffect`, `DataOperation`, runtime classes
- [Theme](theme-reference.md): `UITheme`, `brand` derivation, colors, typography, spacing, shape
- [Examples](examples.md): token-efficient v8 JSON examples for every major feature
