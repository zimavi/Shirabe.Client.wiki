# Dev: Themes and Styles

How colours, styles, icons and animation are organised, and how to change them without surprises.

## Colours are tokens, not values

Views never contain a colour like `#232327`. They refer to a **token**:

```xml
<Border Background="{DynamicResource SurfaceBrush}" />
```

The tokens are brushes defined in `Shirabe.Client/Styles/Theme.axaml`:

| Token | Meaning |
|---|---|
| `AppBackgroundBrush` | The window |
| `SidebarBrush` | The sidebar and the bottom bar |
| `SurfaceBrush`, `SurfaceHoverBrush` | Cards and rows, and their hover |
| `DividerBrush` | Thin lines |
| `TextPrimaryBrush`, `TextSecondaryBrush` | Normal and quieter text |
| `TrackBrush` | The empty part of a slider |
| `AccentBrush` | The accent colour |

Always use **`DynamicResource`** (not `StaticResource`) for these, so they follow when the theme changes while the app runs.

## Themes are just data

A theme is the record `Theme` in `Services/Theme.cs`: a name and nine colours. Two are built in (`Dark`, `Oled`); more come
from `.json` files in the `themes` folder (the format is in [[Settings]]). `ThemeCatalog` loads them, and lists files it
could not use together with the reason, instead of failing quietly.

`Services/Appearance.cs` is what applies a theme. It listens to the settings and to the player, and **replaces the token
brushes in the application's resources**; because views use `DynamicResource`, everything updates at once. It also does the
accent:

- the accent is the theme's, **or** the colour of the playing song's cover when *Follow the cover* is on and the cover has a
  usable colour (`CoverAccent` decides; a grey cover keeps the theme's accent);
- there is **one** accent brush whose colour fades (`ColorTransition`), so changing songs blends the colour, unless
  *Reduce motion* is on;
- Fluent's own controls (switch, selection, focus) are given the accent through its palette.

The design-time defaults in `Theme.axaml` are copies of the `Dark` theme so the previewer looks right. `Theme.Dark` says "keep in
sync", and means it.

> Themes are dark only for now. The accent logic and the Fluent palette assume dark surfaces. A light theme is a real piece of
> work, not just another JSON file.

## Adding a colour

1. Add a field to `Theme` and a key in `Theme.Parse` (with `Dark`'s value as the fallback, so old theme files keep working).
2. Add a token to `Theme.axaml` and a `Set("...")` line in `Appearance.Apply`.
3. Use it as a `DynamicResource`. Add the key to the table in [[Settings]].
4. Test the parsing in `ThemeTests`.

## Styles

`Shirabe.Client/Styles/Controls.axaml` holds the app's styles. The habit is **classes**, not repeated properties:

| Class | What it is |
|---|---|
| `Button.accent` | The main button of a view (filled with the accent) |
| `Button.quiet` | A calm, flat button |
| `Button.icon` | A round icon button (add `.active` to show it is on) |
| `Button.nav` | A sidebar entry (add `.selected`) |
| `Button.play` | The big play button |
| `TextBlock.section` | A small caps section heading |
| `TextBlock.page-title` | A page title |

A few controls have their own template there, such as `SettingRow` and the sliders (`Theme="{StaticResource ShirabeSlider}"`).
Rules of thumb:

- Match what is there. Look at a similar view before you invent a new look.
- A style you use in two places belongs in `Controls.axaml`, with a comment saying why it exists.
- Avalonia styles have *selectors* much like CSS. A more specific selector wins over a less specific one, and a later one over
  an earlier one.

## Icons

Icons are vector paths in `Styles/Icons.axaml`, drawn on a 24 by 24 grid:

```xml
<StreamGeometry x:Key="Icon.Lyrics">M5 3 H19 A3 3 0 0 1 22 6 ...</StreamGeometry>
```

and used with `<PathIcon Data="{DynamicResource Icon.Lyrics}" />`, which takes the text colour. To add one, add a
`StreamGeometry` with an `Icon.` key. Keep icons simple and filled, like the existing ones. Settings pages name theirs `Icon.Settings.<Page>`.

The app icon and installer artwork are separate: `packaging/art/make_art.py` draws them.

## Motion

Everything that animates is under a class called **`.motion`**, which the main window carries *unless* the user turned on
*Reduce motion*. So one switch turns off everything. The pattern in `Controls.axaml`:

```xml
<Style Selector=".motion Panel.queue-panel">
    <Setter Property="Transitions">
        <Transitions>
            <DoubleTransition Property="Opacity" Duration="0:0:0.2" />
        </Transitions>
    </Setter>
</Style>
```

When you add an animation, put it under `.motion`. Keep it short (a fifth of a second, not a second) and never let information
depend on it. For motion in code (the lyrics' smooth scrolling), check `TopLevel.GetTopLevel(this)?.Classes.Contains("motion")`.

## Fonts and sizes

The font is Inter, loaded in `Program.cs` (`.WithInterFont()`). Sizes are mostly in the styles: body text is the default,
secondary lines are 12, titles 18 to 20. The lyrics text size is the one thing the user can change; its rows simply
**inherit** `FontSize` from the list they are in, so one binding sets them all.

Next: [[Dev Library and Database]].
