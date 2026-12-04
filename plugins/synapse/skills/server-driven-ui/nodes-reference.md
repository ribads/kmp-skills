# Node Types Reference (Schema v8)

## Base Fields (every `UINode`)

| Field | JSON Key | Type | Default | Description |
|-------|----------|------|---------|-------------|
| `id` | `"id"` | `String?` | `null` | Optional identifier / Compose key / fallback state key |
| `modifier` | `"modifier"` | `UIModifier?` | `null` | Styling, layout, padding, scroll, click, and semantics modifiers |
| `visibility` | `"visibility"` | `UIVisibility?` | `null` | Static visibility: `Visible`, `Invisible`, `Gone` |
| `whenCondition` | `"when"` | `DataExpr?` | `null` | Inline reactive visibility expression. When falsy, the node is omitted (like `Gone`). Prefer this over a `Conditional` with no `elseNode`. |

---

## Layout Nodes

| Type | Key Fields (with defaults) | Notes |
|------|----------------------------|-------|
| `Column` | `children`, `verticalArrangement`, `horizontalAlignment`, `spacing: Float?` | Supports `modifier.verticalScroll = true` and child `modifier.weight` |
| `Row` | `children`, `horizontalArrangement`, `verticalAlignment`, `spacing: Float?` | Supports `modifier.horizontalScroll = true` and child `modifier.weight` |
| `FlowRow` | `children`, `horizontalArrangement`, `spacing: Float?`, `crossAxisSpacing: Float?` (defaults to `spacing`) | Wrapping horizontal layout for tag clouds, badges, action pills |
| `Box` | `children`, `contentAlignment` | Stacking overlay layout |
| `LazyColumn` | `children`, `verticalArrangement`, `spacing`, `dataSource`, `itemTemplate`, `filter: DataExpr?`, `limit: Int?`, `groupBy`, `groupHeader`, `stickyHeaders: Boolean = false`, `searchKey`, `searchFields` | Scrollable vertical list; `groupHeader` reads `{{group.key}}` / `{{group.count}}` (or `{{item.group.*}}`) |
| `LazyRow` | `children`, `horizontalArrangement`, `verticalAlignment`, `spacing`, `dataSource`, `itemTemplate`, `filter: DataExpr?`, `limit: Int?`, `searchKey`, `searchFields` | Scrollable horizontal list |
| `LazyGrid` | `columns: Int = 2` (`1..12`), `children`, `verticalArrangement`, `horizontalArrangement`, `spacing`, `dataSource`, `itemTemplate`, `filter: DataExpr?`, `limit: Int?`, `searchKey`, `searchFields` | Scrollable vertical grid |
| `HorizontalPager` | `children`, `dataSource`, `itemTemplate`, `filter: DataExpr?`, `limit: Int?`, `showIndicator: Boolean = true`, `bind: String?` (`long` 0-based index), `spacing: Float?` | Horizontal swipeable pager with optional dot indicator |
| `Spacer` | *(modifier only)* | Use `{"height": 16}` or `{"weight": 1}` |
| `Card` | `children`, `layout: UICardLayout = Column`, `spacing: Float?`, `actionId`, `actionArgs: Map<String, DataExpr>?`, `bind`, `value` (templates) | **Defaults to vertical full-width `Column`** (no inner `Column` needed; supports child `weight`). Set `"layout": "Stack"` for overlays. With `bind` + `value`, renders `SelectableCard`. |
| `Expandable` | `header: UINode` (req), `children: List<UINode> = []`, `initiallyExpanded: Boolean = false`, `bind` | Collapsible section (uses `children`, NOT `content`) |

---

## Content Nodes

| Type | Key Fields (with defaults) |
|------|----------------------------|
| `Text` | `content` (templates), `style: UITypographyToken?`, `textFormat: UITextFormat?`, `conditionalFormats: List<UIConditionalTextFormat>?` (`[{"when": DataExpr, "format": UITextFormat}]`, first true wins), `conditionalTextFormat: Map<String, UITextFormat>?`, `actionId`, `actionArgs`, `maxLines: Int?` |
| `MoneyText` | `amount: Long = 0` (minor units), `currency: String = "GBP"` (supported: `NGN`, `GBP`, `USD`, `EUR`, `JPY`, `CHF`, `CAD`, `AUD`, `NZD`, `CNY`, `HKD`), `style`, `textFormat`, `bind` (read-only `long` / `item.*` / `record.*`) |
| `Image` | `url` (templates; blank draws skeleton placeholder), `contentDescription` (templates), `actionId`, `actionArgs`, `contentScale: UIContentScale?` (`Fit` default, `Crop`) |
| `Icon` | `icon: UIIcon?` (bundled glyph, offline, wins over `url` — **field is `icon`, NOT `name`**), `size: Float?` (default `24`), `intent: UITextIntent?`, `container: UIIconContainer?` (`Circle` / `Rounded`, 1.75x `size`), `url`, `adaptive: Boolean = false`, `actionId`, `actionArgs` |
| `Skeleton` | `cornerRadius: Float?` (defaults to theme text radius). Shimmer placeholder; defaults to `fillMaxWidth` and `16dp` height when unset in `modifier`. |
| `RichText` | `content` (Markdown + templates), `style: UITypographyToken?`. Supports `#`–`####` headings, `**bold**` / `__bold__`, `*italic*` / `_italic_`, `***bold italic***`, `~~strike~~`, `` `code` ``, safe links `[text](https://...)` (`https:`, `http:`, `mailto:`, `tel:`), fenced code blocks (` ```lang `), blockquotes (`> `), nested unordered/ordered lists (up to 4 levels), and GFM pipe tables. |

---

## Button Node (Unified)

Replaces legacy `PrimaryButton`, `OutlineButton`, `SmallButton`, `SmallOutlineButton` (all removed in v8).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `title` | `String` | `""` | Label text (templates) |
| `variant` | `UIButtonVariant` | `Primary` | `Primary` (filled), `Outline` (bordered), `Ghost` (text/icon) |
| `size` | `UIButtonSize` | `Default` | `Default` or `Small` |
| `icon` | `UIIcon?` | `null` | Bundled leading glyph (wins over `leadingImageUrl`) |
| `leadingImageUrl` | `String?` | `null` | Remote leading icon URL |
| `trailingImageUrl` | `String?` | `null` | Remote trailing icon URL |
| `state` | `UIButtonState` | `Enabled` | Static fallback (`Enabled`, `Disabled`, `Loading`) |
| `stateCondition` | `String?` | `null` | Named condition key enabling/disabling the button |
| `enabledWhen` | `DataExpr?` | `null` | Inline expression enabling/disabling the button (wins over `stateCondition`/`state`) |
| `loadingCondition` | `String?` | `null` | Named condition key showing `Loading` spinner |
| `loadingWhen` | `DataExpr?` | `null` | Inline expression showing `Loading` spinner (highest priority) |
| `actionId` | `String` | `""` | Action dispatched on tap |
| `actionArgs` | `Map<String, DataExpr>?` | `null` | Parameters resolved on tap and sent under `_actionArgs` |
| `confirm` | `UIConfirmation?` | `null` | Inline confirmation dialog shown before dispatching `actionId` |

---

## Input Nodes

All inputs use `bind` (NEVER `stateKey`) and `onChangeActionId` (NEVER `onValueChangeActionId` etc.). `label`, `placeholder`, and `footerText` support `{{...}}` templates.

| Type | Key Fields (with defaults) |
|------|----------------------------|
| `TextField` | `label`, `placeholder = ""`, `initialValue = ""`, `isError = false`, `footerText`, `bind` (`string`), `onChangeActionId` (`value`) |
| `PasswordField` | Same as `TextField` (obscured text) |
| `CurrencyField` | `label`, `placeholder = ""`, `initialAmount: Long = 0`, `currency = "GBP"` (same ISO set as `MoneyText`), `bind` (`long`), `onChangeActionId` (`amount`) |
| `SelectionField` | `label`, `placeholder = ""`, `value = ""` (templates), `isError = false`, `actionId`, `actionArgs` |
| `DropdownField` | `label`, `placeholder = ""`, `options: List<UISelectionOption> = []`, `optionsRef: String?`, `isError = false`, `footerText`, `bind` (`string`), `onChangeActionId` (`value`) |
| `TextArea` | Same as `TextField` plus `minLines: Int = 4`, `maxLines: Int = 4` |
| `NumberField` | `label`, `placeholder = ""`, `min: Double?`, `max: Double?`, `step: Double?`, `decimals: Int = 0` (`0` = `long`, `>0` = `double`), `bind`, `onChangeActionId` (`value`) |
| `SearchBar` | `placeholder = "Search..."`, `bind` (`string`), `onChangeActionId` (`value`); includes clear button when non-empty |
| `ImagePicker` | `bind` (`string` URI), `placeholder` |
| `DatePicker` | `label`, `placeholder = "Choose a date"`, `selectedDate: Long?`, `minDate: Long?`, `maxDate: Long?`, `bind` (`long` epoch ms), `onChangeActionId` (`date`, plus `done = true` on Done) |
| `TimePicker` | `label`, `is24Hour = true`, `bind` (`"HH:mm"` string), `onChangeActionId` (`hour`, `minute`, `time`) |
| `RatingInput` | `maxStars: Int = 5` (`1..20`), `bind` (`long`), `onChangeActionId` (`rating`) |
| `ChipGroup` | `options: List<UISelectionOption> = []`, `optionsRef: String?`, `multiSelect = false` (`true` = `stringList`, `false` = `string`), `bind`, `onChangeActionId` (`selection: List<String>`) |
| `Slider` | `min: Float = 0`, `max: Float = 1`, `step: Float = 0`, `showValue = false`, `label`, `bind` (`double`), `onChangeActionId` (`value`) |
| `Stepper` | `min: Int = 0`, `max: Int = Int.MAX_VALUE`, `step: Int = 1`, `label`, `bind` (`long`), `onChangeActionId` (`value`) |
| `Timer` | `label`, `autoStart = false`, `bind` (`long` elapsed ms) |

`UISelectionOption`: `{"key": "id", "label": "Label"}`. Define shared option lists in `UIScreen.$options` and reference via `"optionsRef"`.

---

## Toggle & Progress Nodes

| Type | Key Fields (with defaults) |
|------|----------------------------|
| `Checkbox` | `label` (templates), `bind` (`boolean`), `onChangeActionId` (`checked`) |
| `Switch` | `label` (templates; row fills width when label set), `bind` (`boolean`), `onChangeActionId` (`checked`) |
| `RadioGroup` | `options: List<UISelectionOption> = []`, `optionsRef: String?`, `orientation: UIOrientation = Vertical`, `bind` (`string`), `onChangeActionId` (`selection`) |
| `ProgressBar` | `value = "0"` (templates), `max = "1"` (templates), `label` (templates), `showPercentage = false`, `color` (hex), `animate = true` |
| `CircularProgress` | Same as `ProgressBar`, with `showPercentage = true` |

---

## Structured Component Nodes

| Type | Key Fields (with defaults) |
|------|----------------------------|
| `Divider` | *(modifier only)* |
| `Scaffold` | `topBar: UINode?`, `bottomBar: UINode?`, `fab: UINode?`, `children: List<UINode> = []` (**uses `children`, NOT `content`**) |
| `TopNavBar` | `title` (templates), `leadingIcon: UINavBarLeadingIcon?`, `trailingActions: List<UINavBarAction> = []` |
| `Section` | `title`, `actionLabel`, `actionId`, `actionArgs`, `grouped = false`, `emptyText`, `children`, `dataSource`, `itemTemplate`, `filter: DataExpr?`, `limit: Int?`, `searchKey`, `searchFields` |
| `ListItem` | `title`, `overline`, `subtitle`, `icon: UIIcon?`, `iconField`, `check`, `value`, `amountKey`, `currency`, `chevron = false`, `actionId`, `actionArgs` |
| `Tray` | `children: List<UINode> = []` (**NOT `content`**), `bind: String?` (boolean open/close state; auto-clears on dismiss), `dismissActionId`, `isSwipeDismissible = true`, `scrollable = false`, `stickyBottom: UINode?` |
| `TabLayout` | `tabs: List<UITab> = []` (`UITab`: `label`, `children` — **NOT `content`**), `bind` (`long` 0-based index) |
| `ConfirmDialog` | `title`, `message`, `confirmLabel = "Confirm"`, `cancelLabel = "Cancel"`, `confirmActionId`, `confirmActionArgs`, `bind` (`boolean`). For inline confirmations, prefer `Button.confirm` or `DataMutation.confirm`. |
| `EmptyState` | `icon: UIIcon?` (wins over `iconUrl`), `iconUrl`, `title` (templates), `subtitle` (templates), `actionLabel` (templates), `actionId`, `actionArgs` |

### TopNavBar helpers

- `UINavBarLeadingIcon` (`"type"`): `back` (`actionId`), `close` (`actionId`), `menu` (`actionId`), `custom` (`icon: UIIcon?`, `iconUrl = ""`, `actionId`).
- `UINavBarAction`: `label: String?`, `icon: UIIcon?`, `iconUrl: String?`, `actionId = ""`, `actionArgs: Map<String, DataExpr>?`. Shows either all icon actions (when every drawable action has an icon; `label` provides accessibility text) or the first text-only `label` action.

### Record Binds (`item.<field>` & `record.<field>`)

On any node with `bind` (or `ListItem.check`/`amountKey`), `item.<field>` binds to the enclosing list row's record and `record.<field>` binds to the page's `record`. Writes dispatch `renderer:setItemField:<field>` automatically — no mutation needed.

---

## Chart Nodes

All support static data (`series`/`slices`) or collection binding (`dataSource` + `labelField`, optional `valueField` summed or counted, optional `filter: DataExpr?`).

| Type | Key Fields (with defaults) |
|------|----------------------------|
| `BarChart` | `series: List<UIChartSeries> = []`, `title`, `showGrid = true`, `showValues = false`, `animate = true`, `cornerRadius = 8`, `dataSource`, `valueField`, `labelField`, `filter: DataExpr?` |
| `LineChart` | `series: List<UIChartSeries> = []`, `title`, `showGrid = true`, `showDots = true`, `smoothCurve = true`, `showArea = false`, `animate = true`, `lineWidth = 3`, `dotRadius = 5`, `dataSource`, `valueField`, `labelField`, `filter: DataExpr?` |
| `PieChart` | `slices: List<UIPieSlice> = []`, `title`, `donutFraction = 0` (`0..1`), `showPercentages = true`, `showLegend = true`, `animate = true`, `dataSource`, `valueField`, `labelField`, `filter: DataExpr?` |

`UIChartSeries`: `entries: List<UIChartEntry>`, `label?`, `color?`. `UIChartEntry`: `value: Float`, `label = ""`. `UIPieSlice`: `value: Float`, `label?`, `color?`.

---

## Personal App Nodes

| Type | Key Fields (with defaults) |
|------|----------------------------|
| `CalendarView` | `dataSource`, `dateField`, `filter: DataExpr?`, `bind` (`long` day start ms), `itemTemplate`, `emptyText`, `onChangeActionId` (`date`) |
| `HabitGrid` | `dataSource`, `dateField`, `valueField`, `filter: DataExpr?`, `match: RecordMatch?`, `weeks = 15` (`1..52`), `goal: Double?`, `title` (templates), `addActionId` (item context + `day`), `removeActionId` (latest record) |
| `SwipeRow` | `children`, `startAction: UISwipeAction?`, `endAction: UISwipeAction?`. `UISwipeAction`: `label`, `actionId`, `actionArgs?`, `icon?`, `intent?`, `undo = false`, `undoLabel = "Undo"` |
| `Board` | `dataSource`, `statusField`, `columns: List<UIBoardColumn>` (`key`, `label`), `itemTemplate`, `filter: DataExpr?`, `emptyText`, `moveLabel = "Move to"`, `columnWidth = 280` |
| `Agenda` | `dataSource`, `timeField`, `endField`, `titleField`, `subtitleField`, `iconField`, `itemTemplate`, `filter: DataExpr?`, `actionId`, `emptyText` |
| `FlashcardDeck` | `dataSource`, `frontField`, `backField`, `filter: DataExpr?`, `knownActionId`, `againActionId`, `knownLabel = "Got it"`, `againLabel = "Again"`, `flipHint = "Tap to see the answer"`, `emptyTitle = "All done"`, `emptySubtitle`, `restartLabel = "Go again"` |
| `Reminder` | `label = "Remind me"`, `bind` (`boolean`), `timeBind` (`HH:mm`), `repeatBind`, `defaultTime = "09:00"`, `repeatOptions = DEFAULT_REPEAT_OPTIONS`, `optionsRef: String?`, `onChangeActionId` (`enabled`, `time`, `repeat`) |
| `Assist` | `title`, `questionBind`, `placeholder`, `answerBind` (Markdown), `actionId`, `buttonLabel = "Ask"`, `loadingCondition`, `loadingWhen: DataExpr?`, `footnote = "Made on your phone"`, `clearLabel = "Clear"` |
| `ScanField` | `label`, `bind`, `placeholder`, `buttonLabel = "Scan"`, `icon: UIIcon?` (default `photo_camera`), `editable = true`, `actionId` |
| `ShareCard` | `children`, `shareLabel = "Share"`, `bind` (image ref from `MediaProvider.saveImage`), `fileName`, `actionId` |

---

## Composition & Meta Nodes

| Type | Key Fields (with defaults) |
|------|----------------------------|
| `Use` | `component: String` (req), `props: Map<String, JsonElement> = {}`, `children: List<UINode> = []`. Instantiates a `$components` template during `UIScreen.expand()`. |
| `Slot` | `name: String? = null`. Splices `Use.children` inside a `$components` template. |
| `Conditional` | `conditionKey: String?`, `condition: DataExpr?` (wins over `conditionKey`), `thenNode: UINode` (req), `elseNode: UINode?`. Passes parent `Row`/`Column` `weight` through to its branch. Use base `"when"` on a node when no `elseNode` is needed. |
| `OnAppear` | `actionIds: List<String> = []`, `actionArgs: Map<String, DataExpr>?`. Invisible; dispatches every time it enters composition. |
| `Unknown` | Forward-compatible fallback for unrecognized `"type"` values; renders nothing and reports `onUnknownNode`. |

---

## Template Interpolation

Templated fields resolve `{{slot | pipe1 | pipe2}}`:

- **Slots**: `{{key}}` (reads `long` → `double` → `string` → `boolean` → `stringList` comma-space joined), `{{item.field}}` (row field + `{{item._index}}`), `{{record.field}}` (page record), `{{group.key}}` / `{{group.count}}` (also `{{item.group.*}}` inside `groupHeader`), `{{collection.count}}`, `{{now}}` (epoch ms).
- **Pipes**:

| Pipe | Result |
|------|--------|
| `date`, `date:<pattern>` | Formats epoch ms in local time zone (default `dd MMM yyyy`) |
| `number`, `number:<spec>` | `spec`: decimal count (default `2`), `integer`/`int`, or `percent`; append `,grouped` for thousands commas (locale-neutral) |
| `relative`, `relative:<forms>` | Local calendar day offset: `today`, `tomorrow`, `yesterday`, `in 3 days`, `2 days ago` (custom comma-separated forms with `#` for count) |
| `duration` | Milliseconds as `m:ss` or `h:mm:ss` |
| `uppercase`, `lowercase`, `capitalize` | Case transform |
| `plural:<one>,<other>` | `one` when `1`, else `other` |
| `default:<fallback>` | Returns `<fallback>` when value is `null` or empty string `""` |
