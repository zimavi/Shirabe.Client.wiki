# Dev: Plugin Host

How Shirabe loads and runs plugins, and how to add something new for them. If you want to *write* a plugin, read
[[Dev Writing Plugins]]. For the user's view, read [[Plugins]].

## The pieces

```
Shirabe.Plugins.Abstractions   (NuGet: the contract; the only assembly shared with plugins)
Shirabe.Plugins.Packaging      (NuGet: plugin.json and .shplugin)
        ^
Shirabe.PluginHost             (no UI: install, answers, loading, gating, guarded calls)
        ^
Shirabe.Client                 (the app: implements IPluginServices, shows the page, uses the providers)
```

The packages come from their own repository (see [[Dev Architecture]] for how `Shirabe.Metadata` is treated the same way).
**`Shirabe.PluginHost` knows nothing about the UI or the player.** The app gives it what it needs through one interface,
`IPluginServices`: secrets, the language, the log, notifications, the player and the queue.

| In `Shirabe.PluginHost` | What it does |
|---|---|
| `PluginManager` | The one public entry point: install (`.shplugin` or developer folder), enable, disable, reload, remove, order. Remembers the answers in `plugins.json`. Exposes `LyricsProviders`, `CoverProviders` and `MetadataProviders`. |
| `PluginRecord`, `PluginStateFile` | What `plugins.json` holds per plugin: enabled, permission answers, settings, secret names, server hosts, plain-http hosts, developer folder. |
| `LoadedPlugin`, `PluginLoadContext` | One running plugin: its own collectible `AssemblyLoadContext`, its instance and its host object. |
| `PluginHostApi` | The `IPluginHost` a plugin gets. Every member goes through the gate. |
| `PluginGate`, `GatedHandler`, `EventPump` | The permission check, the `HttpClient` handler that checks hosts and redirects, and the per-plugin event queue. |
| `PluginSettings` | Declared fields and their values. |
| `GuardedProvider<T>` | A provider that is called only while allowed, off the caller's thread, with a timeout. |

## Loading and unloading

- Plugins load **after the window shows**: `PluginManager.LoadEnabledAsync()` is called once at startup.
- Each plugin is copied to `plugin-cache/` first (a **shadow copy**), and loaded from there, so its install folder is never
  locked and an update can be installed while the old version runs. Leftover copies are deleted at the next start.
- Each plugin gets its **own collectible load context** with an `AssemblyDependencyResolver`, so two plugins can use different
  versions of a library. **Only `Shirabe.Plugins.Abstractions` comes from the host**, so the plugin's idea of `TrackInfo` and
  Shirabe's are the same type.
- **Stopping** a plugin: cancel, `DisposeAsync` (on a pool thread: a plugin must not be able to deadlock the interface thread),
  cut the host object off (every later call throws), drop every reference, collect, and check a weak reference. If the context
  is still alive the plugin is `RestartRequired` and cannot load again until Shirabe restarts. A plugin that leaks a thread, a
  timer, a static or an event handler ends here. This is the known limit of in-process plugins.
- A marker file is written before a plugin starts. If Shirabe dies while it exists, the plugin is switched off at the next start.
- `--no-plugins` sets `PluginManager.SafeMode`: nothing loads and nothing can be enabled.

## Permissions

A permission is answered by the user, kept in the `PluginRecord`, and **checked at the moment of each call** through
`PluginGate`, so granting and revoking need no reload. Events a plugin has no permission for are dropped, not refused.
A provider's permission is checked in `GuardedProvider.CallAsync`: without it the provider is never called.

Network: `GatedHandler` allows `https` only (plain `http` for a host the user accepted after the warning), only on allowed
hosts, and re-checks every redirect (at most five). A *server address* setting adds its host to the requested permissions.

## Threads

Plugin code **never runs on the interface or audio thread**. Provider calls go through `GuardedProvider`, which also enforces the
timeout (`PluginManager.CallTimeout`, ten seconds). Events go through a per-plugin `EventPump`: ordered, and a slow handler delays
only its own plugin. Calls that control the player are posted to the interface thread by the app's adapters.

When you take a list out of what a provider returned, **copy it inside the call**: walking a plugin's list is running plugin code.
`PluginMetadataSource` does `Take(20).ToArray()` inside the lambda for that reason.

## What the app does with each kind

All in `Shirabe.Client/Plugins/` unless said otherwise.

| Kind | Where | Behaviour |
|---|---|---|
| Lyrics | `PluginLyricsSource`, chained in `App.axaml.cs` with `FirstLyricsSource` (`Shirabe.Core/Lyrics`) | Local first, then plugins in the user's order, first answer wins. Never cached to disk. Asked only while the panel is open. |
| Covers | `PluginCoverSource`, `LinkedCovers`, `DiscordPresence`, `LocalLibrary.PluginCovers.cs`, table `PluginCovers` | The plugin gives an address; the library downloads it with the existing checks (https, size, hash) and remembers it per recording. The Discord card order is: metadata link, plugins, iTunes. |
| Metadata | `PluginMetadataSource`, `PropertiesViewModel` | All plugins are asked at once. Each candidate is parsed with `Shirabe.Metadata` and refused unless it is one valid `community` document of at most 1 MiB. The user previews through the normal `ApplyViewModel`. |
| Playback and queue | `PluginPlayer.cs` (adapters over `PlayerViewModel`), `PlaybackQueue.MoveItem` | `PluginServices.UsePlayer(...)` is called before plugins load. Until then a plugin that asks gets an exception that says so. |
| Settings | `PluginsSettingsViewModel`, `PluginCardViewModel`, `PluginFieldViewModels`, `PluginsSettingsView` | Declared fields are drawn with the usual `SettingRow`. Permission texts come from `Plugins_Perm_<id>` strings (dots become underscores), see `PluginPermissionText`. |

`PluginServices` is the app's `IPluginServices`: the secret store (`ISecretStore`, names prefixed with the plugin id, memory
only where the platform has none), the log (`LogOf(id)` feeds the **Activity** list), notifications, and `DeleteDataAsync`
(forgets remembered covers when a plugin is removed with its data).

## Adding a capability

Say a plugin should be able to offer something new. In order:

1. In the **Shirabe.Plugins** repo: add the contract to Abstractions (async, `CancellationToken`, plain serializable records,
   **no streams, delegates or live host objects**, so the contract can later cross a process boundary), a permission id in
   `PluginPermissions`, a `Register` overload, and a test. Bump the contract version (`PluginApi.Version`) and publish.
2. In `PluginManager`: expose the providers like `MetadataProviders` (`Providers<T>(permission)`), and have `PluginHostApi`
   register them.
3. In the app: an adapter in `Shirabe.Client/Plugins/` that **checks what comes back like anything from outside** (size,
   scheme, format), and wiring in `App.axaml.cs`.
4. Strings `Plugins_Perm_<id>` and `Plugins_Perm_<id>_description`, in English only, with translator comments; Crowdin does
   the rest ([[Dev Settings Modules]]).
5. Tests (below), and the **real app on a scratch library**.

## Tests

- `Shirabe.Tests.Plugins/TestPlugin` is a fixture plugin that is built with the tests. It registers a provider of every kind and
  has behaviours you switch on from a test (`Behave("metadata-hang")`): throw or hang when starting or in a provider, and
  keep a reference to itself (`leak`) so it cannot be unloaded.
- `PluginHostTestBase` installs it into a scratch folder and gives the tests a test implementation of `IPluginServices`.
- `PluginManagerTests` (install, answers, reload, unload and leak detection), `PluginGatingTests` (each permission granted and
  denied, redirects), `PluginSettingsTests`, `PluginPlayerTests`, and one test class per kind
  (`PluginLyricsSourceTests`, `PluginCoverTests`, `PluginMetadataTests`).
- Unloading is checked with a weak reference, so these tests are sensitive to anything that keeps the plugin alive. If a new test
  makes `Disabling_unloads_a_well_behaved_plugin_completely` flaky, look for something holding the context before you loosen it.

## Later

Out-of-process hosting is planned: the same executable started with `--plugin-host`, talking to the app over a protocol. That is
why the contract has no live objects. OS sandboxing, signing and a plugin index come after it.
