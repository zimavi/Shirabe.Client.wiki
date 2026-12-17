# Dev: Settings Modules

The settings screen is **modular on purpose**: a list of pages, each a small view model and view. Adding a setting, or a whole
page, takes a few minutes and touches few files. This article walks through both, using the lyrics settings as the example.

## How the pieces fit

```
AppSettings                  <- every setting is a property here; saved to settings.json at once
    ^
SettingsViewModel            <- the list of pages and the one that is open
    |-- GeneralSettingsViewModel      (a SettingsPageViewModel)
    |-- AudioSettingsViewModel
    |-- CodecsSettingsViewModel
    |-- AppearanceSettingsViewModel
    |-- LyricsSettingsViewModel
    |-- ShortcutsSettingsViewModel
    |-- ConnectionsSettingsViewModel
    |-- PluginsSettingsViewModel
    '-- AboutViewModel
```

Each page view model is shown by a view with the matching name (`LyricsSettingsViewModel` is shown by `LyricsSettingsView`; see
[[Dev Views and View Models]]). The page's rows use `SettingRow`, a control with a title and description on the left and the
control on the right.

## A. Adding a setting

### 1. A property in `AppSettings`

`Shirabe.Client/Services/AppSettings.cs`:

```csharp
/// <summary>Size of the lyrics text in points; the lyrics panel keeps it between 12 and 32.</summary>
[ObservableProperty]
public partial double LyricsTextSize { get; set; } = 17;
```

That is the whole persistence story:

- The **initial value is the default**. A setting missing from `settings.json` keeps it, so adding settings needs no migration.
- Every change is **saved at once** (`OnPropertyChanged` calls `Save`, which writes a temp file and swaps it, so a crash cannot
  leave half a file). There is no Save button anywhere.
- An unreadable settings file means defaults, and it is replaced the next time something changes.
- The file is plain JSON of the properties, so use types JSON handles (bool, numbers, strings).

### 2. Show it on a page

In the page's view, bind through the page's `Settings` property:

```xml
<views:SettingRow Title="{loc:T Lyrics_TextSize}" Description="{loc:T Lyrics_TextSizeDescription}">
    <Slider Minimum="12" Maximum="32" Value="{Binding Settings.LyricsTextSize, Mode=TwoWay}"
            AutomationProperties.Name="{loc:T Lyrics_TextSizeName}" />
</views:SettingRow>

The texts are keys of `Resources/Strings.resx`, each with a translator comment (`xmlns:loc="using:Shirabe.Client.Localization"`).
```

A `ToggleSwitch` with `IsChecked="{Binding Settings.SomeFlag}"` is the usual control for a yes/no setting. A value text next
to a slider is a property on the page view model that re-raises when the setting changes (see `LyricsSettingsViewModel.TextSizeText`).

### 3. Use it where it matters

Whoever needs the value receives `AppSettings` and reacts to `PropertyChanged`:

```csharp
_settings.PropertyChanged += (_, e) =>
{
    if (e.PropertyName == nameof(AppSettings.LyricsTextSize)) OnPropertyChanged(nameof(FontSize));
};
```

Do the reading **where the effect is**, not in the settings page. For example `LyricsViewModel(player, source, settings)` reads
the text size and the highlight delay, and `DiscordPresence(player, settings)` reads the Discord switches. The `Appearance`
service listens for the theme and reduce-motion settings.

**Be defensive about values.** Settings come from a file anyone can edit. `LyricsViewModel` clamps the size to 12 to 32 and the
delay to ±1000 ms regardless of what the file says.

### 4. A test

`Shirabe.Tests/AppSettingsTests.cs` checks the defaults. Add yours:

```csharp
Assert.Equal(17, settings.LyricsTextSize);
```

and test the behaviour where you use it (for example the clamping in `LyricsViewModelTests`).

## B. Adding a settings page

Say you want a **Playback** page.

### 1. The page view model

`Shirabe.Client/ViewModels/PlaybackSettingsViewModel.cs`:

```csharp
public sealed class PlaybackSettingsViewModel(AppSettings settings)
    // keys of Strings.resx for the title and the one-line description, then an icon from Styles/Icons.axaml
    : SettingsPageViewModel("Playback_Title", "Playback_Description", "Icon.Settings.Playback")
{
    public AppSettings Settings { get; } = settings;
}
```

### 2. The page view

`Shirabe.Client/Views/PlaybackSettingsView.axaml` (and the one-line code-behind, `InitializeComponent()`):

```xml
<UserControl ... x:Class="Shirabe.Client.Views.PlaybackSettingsView" x:DataType="vm:PlaybackSettingsViewModel">
    <StackPanel Spacing="6">
        <TextBlock Classes="section" Text="{loc:T Playback_SectionCrossfade}" />
        <views:SettingRow Title="{loc:T Playback_Crossfade}" Description="{loc:T Playback_CrossfadeDescription}">
            <ToggleSwitch IsChecked="{Binding Settings.CrossfadeEnabled}"
                          AutomationProperties.Name="{loc:T Playback_Crossfade}" />
        </views:SettingRow>
    </StackPanel>
</UserControl>
```

Group related rows under a `TextBlock Classes="section"` heading, as the other pages do. Look at `LyricsSettingsView.axaml` for a
page with sliders, a switch group and a timing section.

### 3. List it

In `SettingsViewModel`'s constructor:

```csharp
Pages =
[
    new GeneralSettingsViewModel(settings),
    new AudioSettingsViewModel(settings, output, player),
    new CodecsSettingsViewModel(settings),
    new PlaybackSettingsViewModel(settings),          // <- here
    new AppearanceSettingsViewModel(settings, themes),
    // ... Lyrics, Shortcuts, Connections, About
];
```

The order here is the order in the list. Done: the list shows it, picking it shows the view.

### 4. Update the test that lists the pages

`SettingsViewModelTests` checks the titles in order. Add yours there. Other tests there check that every page has a view
and names an icon that exists, and `LocalizationTests` that every key used exists.

## Things to keep in mind

- **One page, one topic.** If a page needs more than a screen, split it.
- **Say what a setting does in plain words**, and mention privacy when it is about the network (see the Connections page).
- **Do not put a setting or a feature behind payment** without a reasonable case, such as covering its running costs.
  Cosmetic extras may be paid ([[Dev Contributing]]).
- **Offer a way back.** Settings that hide or disable things should say how to bring them back.

Next: [[Dev Themes and Styles]].
