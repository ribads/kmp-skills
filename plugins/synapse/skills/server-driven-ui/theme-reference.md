# UITheme Reference (Schema v8)

JSON-declarable theme overriding the design system at render time. A payload carries it as `UIScreen.theme`; pass it to `RenderedPageConfig.theme` (navigation) or wrap the renderer in `WithRenderedTheme(theme, fontResolver, merge) { ... }`.

```kotlin
@Serializable
data class UITheme(
    val brand: String? = null,            // hex #RRGGBB or #AARRGGBB
    val accent: String? = null,           // hex; defaults to brand
    val neutral: UIThemeNeutral? = null,  // Tinted (default), Warm, Cool, Gray
    val corners: UIThemeCorners? = null,  // Sharp, Soft (default), Round
    val colors: UIThemeColors? = null,
    val typography: UIThemeTypography? = null,
    val spacing: UIThemeSpacing? = null,
    val shape: UIThemeShape? = null,
)
```

---

## Brand-Derived Theme (Recommended)

`brand` alone derives every color role across both light and dark appearances with guaranteed WCAG contrast (7:1 primary text, 4.5:1 secondary/intent/button labels, 3:1 dark filled controls):

```json
{
  "theme": {
    "brand": "#1B2A4A",
    "accent": "#C9A96E",
    "neutral": "Warm",
    "corners": "Round"
  }
}
```

- `brand`: exact color used whenever it carries a white label at 4.5:1 (or dark label for light hues); darkened in lightness otherwise, and lightened in dark mode if too dark against the page.
- `accent`: colors the `Emphasis` intent palette (`accent` content/surface/border); defaults to `brand`.
- `neutral`: tints surfaces, borders, and text (`Tinted` = subtle brand tint, `Warm` = cream/warm grays, `Cool` = blue-grays, `Gray` = pure neutral).
- `corners`: `Sharp` (button 4, card 6, chip 6), `Soft` (Synapse defaults: button 8, card 12, chip 100), or `Round` (pill button 100, card 20).
- Explicit `colors` and `shape` fields still override individual derived roles.

---

## UIThemeColors

```kotlin
@Serializable
data class UIThemeColors(
    val surface: UIThemeSurface? = null,
    val surfaceInteractive: UIThemeSurfaceInteractive? = null,
    val border: UIThemeBorder? = null,
    val element: UIThemeElement? = null,
    val elementInteractive: UIThemeElementInteractive? = null,
    val shadow: UIThemeShadow? = null,
    val intents: UIThemeIntents? = null,
)
```

- **UIThemeSurface**: `primaryLight`, `secondaryLight`, `subtleLight`, `primaryDark`, `secondaryDark`, `subtleDark` (hex `String?`)
- **UIThemeSurfaceInteractive**: `enabledOnLight`, `hoverTapOnLight`, `disabledOnLight`, `enabledOnDark`, `hoverTapOnDark`, `disabledOnDark`
- **UIThemeBorder**: `primaryOnLight`, `secondaryOnLight`, `emphasisOnLight`, `primaryOnDark`, `secondaryOnDark`, `emphasisOnDark`
- **UIThemeElement**: `primaryOnLight`, `secondaryOnLight`, `primaryOnDark`, `secondaryOnDark`
- **UIThemeElementInteractive**: `enabledOnLight`, `hoverTapOnLight`, `disabledOnLight`, `enabledOnDark`, `hoverTapOnDark`, `disabledOnDark`
- **UIThemeShadow**: `spotOnLight`, `spotOnDark`
- **UIThemeIntents**: `accent`, `success`, `error`, `warning` (all `UIThemeIntentPalette?`; map directly to `UITextIntent`: `Emphasis`, `Success`, `Error`, `Warning`)
- **UIThemeIntentPalette**: `contentOnLight`, `contentOnDark`, `surfaceOnLight`, `surfaceOnDark`, `borderOnLight`, `borderOnDark`

### Merge & Appearance Rules

- Light/dark field pairs map onto the host app's light and dark schemes (`/synapse:ui-element`); the payload never forces light or dark mode.
- Unset color fields keep the host's value. A `brand` also derives `surface.raised` and `surface.skeleton`.
- With `WithRenderedTheme(..., merge = RenderedThemeMerge.ColorsOnly)`, only colors apply; the host keeps its type scale, spacing, and radii.
- Under default `RenderedThemeMerge.Replace`, any non-null `theme` resolves unset typography/spacing/shape roles against Synapse defaults (`ResolvedTypography.Default`, `ResolvedSpacing.Default`, `ResolvedShape.Default`).

---

## Typography, Spacing & Shape

### UIThemeTypography

`fontFamily: String?` plus `UIThemeTextStyle?` (`fontSize: Float?`, `fontWeight: Int?`, `lineHeight: Float?`, `letterSpacing: Float?`) for:
`h1`, `h2`, `h3`, `h4`, `headingS`, `headingM`, `button`, `body`, `bodyM`, `bodyS`, `bodyXs`, `labelS`, `labelXs`.

### UIThemeSpacing

`x1`, `x2`, `x3`, `x4`, `x5`, `x6`, `x7`, `x8`, `x9`, `x10`, `x12`, `x14`, `x16`, `x18`, `x22`, `x24`, `x32` (all `Float?` dp).

### UIThemeShape

`button`, `round`, `chip`, `image`, `circle`, `text`, `card` (all `Float?` dp; `circle = null` stays a perfect circle).

```kotlin
// Resolved engine-neutral form (com.ribads.synapse.ui.renderer.theme)
data class ResolvedShape(
    val button: Float, val round: Float, val chip: Float,
    val image: Float, val text: Float, val card: Float, val circle: Float? = null,
)
```

---

## Theme Override Example

```json
{
  "theme": {
    "brand": "#1A73E8",
    "neutral": "Cool",
    "colors": {
      "intents": {
        "warning": { "contentOnLight": "#B26A00", "surfaceOnLight": "#FFF8E1" },
        "success": { "contentOnLight": "#1B5E20", "surfaceOnLight": "#E8F5E9" }
      }
    },
    "typography": {
      "fontFamily": "Inter",
      "h1": { "fontSize": 32, "fontWeight": 700, "lineHeight": 38 }
    },
    "shape": {
      "button": 12,
      "card": 16
    }
  }
}
```
