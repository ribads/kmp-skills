# UIModifier & Enums Reference (Schema v8)

## UIModifier

All fields are optional.

### Reuse

| Field | Type | Description |
|-------|------|-------------|
| `styleRef` | `String?` | Name of a base `UIModifier` in `UIScreen.$styles`. Local properties override inherited ones during `UIScreen.expand()`. |

### Padding

| Field | Type | Description |
|-------|------|-------------|
| `padding` | `Float?` | Uniform padding on all sides (dp, `>= 0`) |
| `paddingHorizontal` | `Float?` | Start and end padding (dp, `>= 0`) |
| `paddingVertical` | `Float?` | Top and bottom padding (dp, `>= 0`) |
| `paddingStart` | `Float?` | Start (LTR: left) padding (dp, `>= 0`) |
| `paddingEnd` | `Float?` | End (LTR: right) padding (dp, `>= 0`) |
| `paddingTop` | `Float?` | Top padding (dp, `>= 0`) |
| `paddingBottom` | `Float?` | Bottom padding (dp, `>= 0`) |

### Sizing

| Field | Type | Description |
|-------|------|-------------|
| `width` | `UIDimension?` | Compact dimension: non-negative number (`48`), `"fill"`, or `"wrap"` |
| `height` | `UIDimension?` | Compact dimension: non-negative number (`48`), `"fill"`, or `"wrap"` |
| `minWidth` | `Float?` | Minimum width in dp (`>= 0`) |
| `maxWidth` | `Float?` | Maximum width in dp (`>= 0`) |
| `minHeight` | `Float?` | Minimum height in dp (`>= 0`) |
| `maxHeight` | `Float?` | Maximum height in dp (`>= 0`) |
| `fillMaxWidth` | `Boolean?` | Expand to fill available width |
| `fillMaxHeight` | `Boolean?` | Expand to fill available height |
| `weight` | `Float?` | Share of free space inside a `Row`, `Column`, or `Card(layout = Column)` (`> 0`; passes through `Conditional`) |
| `aspectRatio` | `Float?` | Width-to-height ratio (`> 0`, e.g. `1.78` for 16:9) |

### Positioning

| Field | Type | Description |
|-------|------|-------------|
| `absoluteX` | `Float?` | X offset in dp |
| `absoluteY` | `Float?` | Y offset in dp |
| `relativeX` | `Float?` | X as fraction of parent width (`0.0..1.0`) |
| `relativeY` | `Float?` | Y as fraction of parent height (`0.0..1.0`) |
| `zIndex` | `Float?` | Stack drawing order (higher renders on top) |

### Appearance

| Field | Type | Description |
|-------|------|-------------|
| `backgroundColor` | `String?` | Hex color (`#RRGGBB` or `#AARRGGBB`) |
| `gradient` | `UIGradient?` | Gradient background sized to the node (applied over `backgroundColor`) |
| `cornerRadius` | `Float?` | Corner radius in dp (`>= 0`); rounds background/border and clips content |
| `borderWidth` | `Float?` | Border stroke width in dp (`>= 0`) |
| `borderColor` | `String?` | Border hex color (`#RRGGBB` or `#AARRGGBB`) |
| `opacity` | `Float?` | Alpha opacity (`0.0..1.0`) |
| `elevation` | `Float?` | Shadow elevation in dp (`>= 0`) |

### Scroll

| Field | Type | Description |
|-------|------|-------------|
| `verticalScroll` | `Boolean?` | Enables vertical scroll on `Column` (ignored on other nodes) |
| `horizontalScroll` | `Boolean?` | Enables horizontal scroll on `Row` (ignored on other nodes) |

### Interaction & Accessibility

| Field | Type | Description |
|-------|------|-------------|
| `clickActionId` | `String?` | Action dispatched when element is tapped (carries `_itemContext` in rows) |
| `clickActionArgs` | `Map<String, DataExpr>?` | Parameters resolved on tap and attached under `_actionArgs` |
| `semantics` | `UISemantics?` | Accessibility overrides (`contentDescription`, `heading`, `role`, `liveRegion`, `mergeDescendants`) |

---

## UIDimension (Compact Only)

Always emit compact primitives in v8 JSON (NEVER emit `{"type": "fixed", "dp": N}`, `{"type": "fill"}`, or `{"type": "wrap"}`):

| Variant | JSON | Description |
|---------|------|-------------|
| Fixed | `48` (any number `>= 0`) | Exact size in dp |
| Fill | `"fill"` | Fill available space |
| Wrap | `"wrap"` | Wrap content |

```json
{ "modifier": { "width": "fill", "height": 200, "paddingHorizontal": 16 } }
```

---

## UIGradient (sealed, discriminator `"type"`)

One color paints solid; empty `colors` paints nothing; `stops` apply when matching `colors.size`.

- **Linear**: `colors: List<String>`, `stops: List<Float>?`, `angle: Float = 0` (`0` = left-to-right, `90` = top-to-bottom).
  ```json
  { "type": "linear", "colors": ["#FF0000", "#0000FF"], "angle": 90 }
  ```
- **Radial**: `colors: List<String>`, `stops: List<Float>?`, `centerX: Float = 0.5`, `centerY: Float = 0.5`, `radius: Float = 0.5` (`> 0`).
  ```json
  { "type": "radial", "colors": ["#FFFFFF", "#000000"], "centerX": 0.5, "centerY": 0.5, "radius": 0.7 }
  ```

---

## Support Data Classes

### UITextFormat

```kotlin
@Serializable
data class UITextFormat(
    val bold: Boolean = false,
    val italic: Boolean = false,
    val underline: Boolean = false,
    val strikethrough: Boolean = false,
    val intent: UITextIntent? = null,
    val backgroundIntent: UITextIntent? = null,
)
```

### UIConditionalTextFormat

```kotlin
@Serializable
data class UIConditionalTextFormat(
    @SerialName("when") val whenCondition: DataExpr,
    val format: UITextFormat,
)
```

### UIConfirmation

```kotlin
@Serializable
data class UIConfirmation(
    val title: String,
    val message: String = "",
    val confirmLabel: String = "Confirm",
    val cancelLabel: String = "Cancel",
    val destructive: Boolean = false,
)
```

### UISemantics

```kotlin
@Serializable
data class UISemantics(
    val contentDescription: String? = null,
    val heading: Boolean? = null,
    val role: UISemanticRole? = null,
    val liveRegion: Boolean? = null,
    val mergeDescendants: Boolean? = null,
)
```

---

## Enums

### UITextIntent

`Warning`, `Emphasis`, `Success`, `Error` (**`Caution` was removed in v8 — always use `Warning`**)

### UIButtonVariant

`Primary`, `Outline`, `Ghost`

### UIButtonSize

`Default`, `Small`

### UIButtonState

`Enabled`, `Disabled`, `Loading`

### UICardLayout

`Column` (default — vertical full-width column), `Stack` (overlay stack)

### UISemanticRole

`Button`, `Checkbox`, `Switch`, `RadioButton`, `Tab`, `Image`

### UITypographyToken

`H1`, `H2`, `H3`, `H4`, `HeadingS`, `HeadingM`, `Button`, `Body`, `BodyM`, `BodyS`, `BodyXs`, `LabelS`, `LabelXs`

### UIIconContainer

`Circle`, `Rounded`

### UIVisibility

`Visible`, `Invisible`, `Gone`

### UIArrangement

`Start`, `End`, `Center`, `SpaceBetween`, `SpaceAround`, `SpaceEvenly`

### UIAlignment

`Start`, `End`, `Center`, `Top`, `Bottom`, `CenterStart`, `CenterEnd`, `TopStart`, `TopEnd`, `BottomStart`, `BottomEnd`

### UIOrientation

`Vertical`, `Horizontal`

### UIContentScale

`Fit` (default), `Crop`
