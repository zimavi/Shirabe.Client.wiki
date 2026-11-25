# Dev: Views and View Models

How the screen is built, and the few conventions that make it easy to add to.

## One idea: a view model is shown by the view with the same name

The UI uses MVVM. A **view model** holds state and commands and knows nothing about controls. A **view** is XAML that
binds to it.

You never write "show this view for that view model" by hand. `Shirabe.Client/ViewLocator.cs` is registered once in `App.axaml`
and does it by **name**: it takes the view model's full type name and replaces `ViewModel` with `View`.

```
Shirabe.Client.ViewModels.SongsViewModel           ->  Shirabe.Client.Views.SongsView
Shirabe.Client.ViewModels.LyricsSettingsViewModel  ->  Shirabe.Client.Views.LyricsSettingsView
Shirabe.Client.Studio.StudioViewModel              ->  Shirabe.Client.Studio.StudioView
```

So **a view model and its view must sit in matching namespaces and be named `FooViewModel` / `FooView`.** If you get a
text box saying `Not Found: ...` instead of your page, the names do not match.

Any control that shows a view model as *content* (`<ContentControl Content="{Binding Something}" />`) gets its view this way.
The main window does it for the current page; the settings page does it for the open settings page.

## Writing a view model

We use [CommunityToolkit.Mvvm](https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/) source generators. The style here uses
**partial properties** (C# 14):

```csharp
public partial class ExampleViewModel : ViewModelBase
{
    [ObservableProperty]
    [NotifyPropertyChangedFor(nameof(Summary))]        // also tell the UI that Summary changed
    public partial int Count { get; set; }

    public string Summary => $"{Count} items";          // a plain computed property

    partial void OnCountChanged(int value) { ... }      // optional: runs when Count changes

    [RelayCommand]
    private void Reset() => Count = 0;                  // generates ResetCommand
}
```

- `[ObservableProperty]` makes a property that raises `PropertyChanged`. Use `[NotifyPropertyChangedFor(...)]` for properties
  computed from it.
- `[RelayCommand]` makes a command named `<Method>Command`; async methods work too (`private async Task LoadAsync()` gives
  `LoadCommand`). `CanExecute = nameof(...)` enables or disables it.
- Derive from **`ViewModelBase`**: it gives you `OnUiThread(Action)`.

### Threads

If something can call you from another thread (events from the audio engine, for example), wrap UI-visible changes:

```csharp
_player.StateChanged += (_, _) => OnUiThread(() => IsPlaying = _player.State == PlaybackState.Playing);
```

`OnUiThread` posts to the UI thread when there is one, and **runs the action inline when there is none**, which is the case in
unit tests. That is why view models are easy to test.

### Keep view models free of controls

View models do not reference Avalonia controls or brushes. They expose plain things (`bool`, `string`, `double`, lists of other
view models) and the view decides how to show them. Where something truly needs a control type, put a **converter** in
`Shirabe.Client/Converters` (see `WordFillConverter`) or a little code-behind in the view.

## Writing a view

```xml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:vm="using:Shirabe.Client.ViewModels"
             x:Class="Shirabe.Client.Views.ExampleView"
             x:DataType="vm:ExampleViewModel">
    <TextBlock Text="{Binding Summary}" />
</UserControl>
```

and next to it `ExampleView.axaml.cs`:

```csharp
public partial class ExampleView : UserControl
{
    public ExampleView() => InitializeComponent();
}
```

- **Always set `x:DataType`.** Bindings are compiled, so a typo in a binding path is a **build error**, not a silent blank.
  Inside a `DataTemplate`, set `x:DataType` on the template too.
- Colours come from `{DynamicResource ...Brush}` so themes work (see [[Dev Themes and Styles]]). Do not hard-code colours.
- Prefer styles and classes (`Classes="quiet"`, `Classes="accent"`, `Classes="icon"`) over repeating properties.
- Texts the person reads come from `Resources/Strings.resx`: `Text="{loc:T Area_Name}"` in XAML, `Loc.Get("Area_Name")`
  in code (see [[Dev Contributing]]). The example above shows a binding; fixed texts are never typed into a view.
- Give buttons an `AutomationProperties.Name`. It helps screen readers, and our UI-automation checks find controls by it.

## Pages, panels and overlays

**Pages.** `MainViewModel` has `CurrentPage`. The main view shows it with a `TransitioningContentControl`. To add a page:

1. Write `FooViewModel : ViewModelBase` and `FooView`.
2. In `MainViewModel`, add an `IsFooSelected` property (listed in the `[NotifyPropertyChangedFor]` of `CurrentPage`) and a
   `ShowFooCommand` that sets `CurrentPage`.
3. In `Views/SidebarView.axaml`, add a button like the others, bound to those two.

(Albums, Artists and Playlists are in the sidebar already, disabled, waiting for their pages.)

**Panels.** The queue and the lyrics slide in from the right. Each is a `Panel` with `Classes="queue-panel"` in `MainView.axaml`
and `Classes.open="{Binding ...}"`; the style in `Controls.axaml` does the sliding, and it is disabled while closed so it
cannot take focus. A player flag decides which is open (`IsQueueOpen`, `IsLyricsOpen`), and opening one closes the other. Copy
the lyrics panel for a new one.

**Dialogs.** There are no separate windows. Things like the properties editor are in-window panels or overlays, shown by
binding a view model to a `ContentControl` (see `Properties` in the songs view and `Editor` in Studio).

## Turning a file picker into something testable

Anything that needs the operating system (choosing a file or a folder) goes behind an interface (`IFilePicker`,
`IFolderPicker` in `Services`), implemented with Avalonia's pickers and replaced by a fake in tests. Do the same for any new
operating-system thing.

Next: [[Dev Settings Modules]].
