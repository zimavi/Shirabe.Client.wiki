# Dev: Plugin Host

How Shirabe loads and runs plugins, and how to add something new for them. If you want to *write* a plugin, read
[[Dev Writing Plugins]]. For the user's view, read [[Plugins]].

## The pieces

```
Shirabe.Plugins.Abstractions   (NuGet: the contract; the only assembly shared with plugins)
Shirabe.Plugins.Packaging      (NuGet: plugin.json and .shplugin)
        ^
Shirabe.PluginHost             (no UI: install, answers, sandboxes, protocol, gating, guarded calls)
        ^                  ^
Shirabe.Client             Shirabe.PluginRunner   (the program one plugin runs in)
```

The packages come from their own repository (see [[Dev Architecture]] for how `Shirabe.Metadata` is treated the same way).
**`Shirabe.PluginHost` knows nothing about the UI or the player.** The app gives it what it needs through one interface,
`IPluginServices`: secrets, the language, the log, notifications, the player and the queue. `Shirabe.Client.Desktop` references
the runner so that publishing includes it.

| In `Shirabe.PluginHost` | What it does |
|---|---|
| `PluginManager` | The one public entry point: install (`.shplugin` or developer folder), enable, disable, reload, remove, order. Remembers the answers in `plugins.json`. Exposes `LyricsProviders`, `CoverProviders`, `MetadataProviders` and `DspFactories`. |
| `PluginDspFactory` | A sound effect of a running full-access plugin. `Create()` refuses a processor whose `Process` or `Reset` lacks an attribute named `RealTimeSafeAttribute` (by name, through the interface map, as the plugin may carry its own copy) and writes why to the plugin's log. |
| `PluginRecord`, `PluginStateFile` | What `plugins.json` holds per plugin: enabled, permission answers, running without a sandbox, full access, settings, secret names, server hosts, plain-http hosts, developer folder. |
| `RemotePlugin`, `LoadedPlugin` | One running plugin, behind `IRunningPlugin`: in a runner process, or (full access only) inside Shirabe. |
| `Ipc/` | The protocol between Shirabe and a runner, and the web request broker. |
| `Sandbox/` | `IPluginSandbox` and one implementation per kind of system: how a runner is started. |
| `PluginLoadContext` | The collectible `AssemblyLoadContext` a plugin is loaded into, in either process. |
| `PluginHostApi` | The `IPluginHost` side that does the work. Every member goes through the gate. |
| `PluginGate`, `GatedHandler`, `EventPump` | The permission check, the `HttpClient` handler that checks hosts and redirects, and the per-plugin event queue. |
| `PluginSettings` | Declared fields and their values. |
| `GuardedProvider<T>` | A provider that is called only while allowed, off the caller's thread, with a timeout. |

## Runner and protocol

One runner process per plugin. **The runner is treated as hostile and enforces nothing**: every call it makes goes through the
plugin's `PluginHostApi` in Shirabe, and so through the permission checks.

- Messages are length-prefixed JSON frames over two inherited anonymous pipes, at most 1 MiB from the runner and 64 MiB from
  Shirabe. The protocol is private, since the runner ships with the app. Anything malformed or too large ends the runner.
- The runner's standard output and error go to the plugin's log.
- `host.Http` is a handler in the runner that asks Shirabe (`HttpBroker`) to send the request through the plugin's own gated
  client. Headers that could redirect it elsewhere, such as `Host`, are dropped.
- A runner that ends by itself leaves its plugin *failed*, with the exit code, until the user reloads it.

## Sandboxes

| Class | Used on | How |
|---|---|---|
| `WindowsSandbox` | Windows | An AppContainer without capabilities per plugin, inside a job object (ends with Shirabe, one process, 512 MiB). The runner's folder is granted read and execute to *ALL APPLICATION PACKAGES*. |
| `BubblewrapSandbox` | Linux | `bwrap` with every namespace unshared, a cleared environment, system folders read-only. |
| `FlatpakSandbox` | Inside a Flatpak | `flatpak-spawn --sandbox --no-network`, started through the runner's `--launch` mode so it dies with Shirabe. |
| `MacSandbox` | macOS | `sandbox-exec` with a deny-default profile and a cleared environment. No network, no keychain; nothing ties the runner's life to Shirabe's. |
| `MissingSandbox` | Everything else | Always unavailable. |

- A sandbox that cannot be set up throws `SandboxUnavailableException`. So does a restricted runner that never says hello (no
  plugin code has run yet). Only then may the user allow running without one (`PluginSandbox.None`).
- A sandbox lets a plugin read the whole folder the runner is in, so Shirabe refuses when that is a shared place such as the
  home or Downloads folder.
- On Linux and macOS the runner **closes the file descriptors it inherited** before loading anything.
- On Linux the runners are started from one long-lived thread, because `--die-with-parent` is tied to the starting thread.
- **Known limit:** the Flatpak portal only sends `SIGINT`, so a plugin that ignores it and blocks its exit outlives Shirabe,
  still confined.

## Loading and unloading

- Plugins load **after the window shows**: `PluginManager.LoadEnabledAsync()` is called once at startup.
- Each plugin is copied to `plugin-cache/` first (a **shadow copy**), and loaded from there, so its install folder is never
  locked and an update can be installed while the old version runs. Leftover copies are deleted at the next start.
- A plugin gets its **own collectible load context** with an `AssemblyDependencyResolver`. **Only
  `Shirabe.Plugins.Abstractions` comes from the host** (or runner), so both sides mean the same types.
- **Stopping** a plugin in a runner: it is asked to stop, and its process is ended.
- **Stopping** a full-access plugin: cancel, `DisposeAsync` (on a pool thread: a plugin must not be able to deadlock the
  interface thread), cut the host object off (every later call throws), drop every reference, collect, and check a weak
  reference. If the context is still alive the plugin is `RestartRequired` and cannot load again until Shirabe restarts.
  `PluginManager.Changed` is raised **before** this starts (the plugin is already gone from the list of effects), so the app can take
  the plugin's sound effects out of the audio chain first; otherwise the engine would still hold a processor and the plugin could not be freed.
- A marker file is written before a plugin starts. If Shirabe dies while it exists, the plugin is switched off at the next start.
- `--no-plugins` sets `PluginManager.SafeMode`: nothing loads and nothing can be enabled.

## Full access

A manifest with `"isolation": "inprocess"` loads as a `LoadedPlugin` inside Shirabe, and only after the user allowed it
(`PluginManager.AllowFullAccessAsync`). That answer, like the one for running without a sandbox, is dropped whenever a package is
installed, because packages are not signed. A developer folder keeps it while its manifest goes on asking.

## Permissions

A permission is answered by the user, kept in the `PluginRecord`, and **checked at the moment of each call** through
`PluginGate`, so granting and revoking need no reload. Events a plugin has no permission for are dropped, not refused.
A provider's permission is checked in `GuardedProvider.CallAsync`: without it the provider is never called.

Network: `GatedHandler` allows `https` only (plain `http` for a host the user accepted after the warning), only on allowed
hosts, and re-checks every redirect (at most five). A *server address* setting adds its host to the requested permissions.
A cover a plugin points to is fetched only if the user allows the plugin that host (`PluginManager.AllowsCoverLink`), or a
sandboxed plugin could send data out inside the address.

## Threads

Plugin code runs in its runner, and even with full access **never on the interface or audio thread**. Provider calls go through `GuardedProvider`, which also enforces the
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
| Sound effects | `PluginEffects` (here), `HibikiAudioPlayer.SetPluginEffects`, `PluginEffectChain` and `PluginDspAdapter` (`Shirabe.Audio`) | `PluginEffects` listens to `PluginManager.Changed` and hands the allowed `DspFactories` to the player, which diffs them against the chain inside one `Pipeline.Update`. The adapter wraps a plugin's processor as a Hibiki one (no Hibiki type reaches a plugin), compiles its `[RealTimeSafe]` methods and runs noise blocks through it in `Prepare`, and forwards `LatencyFrames`. An effect that cannot be prepared is reported once and not retried until it has been left out; one that throws while playing is switched off by the engine (`HibikiAudioPlayer.PluginEffectFailed`) and `PluginManager.SetEffectProblem` puts the reason on the plugin's card. Only full-access plugins: a runner's `Register` throws. |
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
   register them. For a runner, add the call to `Runner` and the runner's host (`Shirabe.PluginRunner`), its messages to
   `Ipc/Wire.cs`, and a proxy in `RemotePlugin` that **checks everything the runner says**.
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
- Plugin tests run the fixture **in the real sandbox** of Windows, Linux (which needs `bubblewrap`) and macOS.
  `WindowsSandboxTests`, `LinuxSandboxTests` and `MacSandboxTests` try to get out, also without the sandbox to show the
  attempts can succeed; CI runs them without skips. `PluginIpcTests`, `PluginRunnerTests` and `PluginHttpBrokerTests` cover the protocol and
  the process, `PluginSandboxTests` and `PluginFullAccessTests` the two permissions to run unrestricted.
- Unloading (full access) is checked with a weak reference, so these tests are sensitive to anything that keeps the plugin alive. If a new test
  makes `Disabling_unloads_a_well_behaved_plugin_completely` flaky, look for something holding the context before you loosen it.

## Later

A limit on how often a plugin may notify, signed plugins and a plugin index.
