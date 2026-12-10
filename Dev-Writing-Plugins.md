# Dev: Writing Plugins

How to write a plugin for Shirabe. If you want to *use* plugins, read [[Plugins]]. If you want to change how Shirabe loads
them, read [[Dev Plugin Host]].

> [!NOTE]
> **Status: experimental.** The contract is version `0.2`. While the major version is 0, every minor version may break it, and
> Shirabe runs a plugin only when its `api` equals the host's exactly. Expect to update plugins.

Plugins are ordinary .NET 10 class libraries. The shared code lives in a separate repository,
[Shirabe.Plugins](https://github.com/zimavi/Shirabe.Plugins), as three NuGet packages:

| Package | For |
|---|---|
| `Shirabe.Plugins.Abstractions` | The contract: entry point, host API, providers, data types, permission ids. No dependencies. |
| `Shirabe.Plugins.Packaging` | `plugin.json` and `.shplugin` files. Shirabe's installer uses it. |
| `Shirabe.Plugins.Sdk` | Reference this one. A base class, small helpers, and a build step that checks your manifest and packs the plugin. |

## A plugin in two files

```
dotnet new classlib
dotnet add package Shirabe.Plugins.Sdk
```

`plugin.json`, next to the project file:

```json
{
  "id": "example.com.hello",
  "name": "Hello",
  "version": "1.0.0",
  "api": "0.2",
  "entry": "Hello.dll",
  "authors": ["you"],
  "permissions": ["notifications"]
}
```

```csharp
using Shirabe.Plugins;

public sealed class HelloPlugin : ShirabePlugin
{
    protected override Task OnStartAsync(CancellationToken cancellationToken)
    {
        Host.Log("Hello from a plugin");
        WhenLanguageChanges((_, _) => Host.Log("Language is now " + Host.Language));
        return Task.CompletedTask;
    }
}
```

`dotnet build` writes `example.com.hello-1.0.0.shplugin` next to the assembly. The build **fails with the reason** if the
manifest breaks a rule, if its `version` differs from the project's `<Version>`, or if `entry` is not the assembly the project
builds. Two switches: `<ShirabePluginPack>false</ShirabePluginPack>` skips the package, and `<ShirabePluginManifest>` names
another manifest file. The build step needs the .NET SDK's MSBuild (`dotnet build`, Rider, VS Code), not Visual Studio's own.

To try it: **Settings → Plugins → Add developer folder...** and pick the build output folder (`bin/Debug/net10.0`). Shirabe loads
from there, so rebuild and press **Reload**; nothing needs packing or installing again.

## The manifest (`plugin.json`)

| Member | Rule |
|---|---|
| `id` | A reversed domain name in lower case (`example.com.lyrics`): letters, digits, `-` and dots, at most 100 characters. It becomes a folder name and never changes between versions. |
| `name` | What the user reads, at most 100 characters. |
| `version` | SemVer, such as `1.2.0` or `1.0.0-beta.1`. |
| `api` | `major.minor` of the contract you built for, `0.2` today (packages 0.3.0 and later). |
| `entry` | File name of your assembly (`Hello.dll`), in the package's top folder. |
| `authors` | At least one name. |
| `description`, `license` | Optional. The licence is an SPDX expression such as `MIT`. |
| `permissions` | What you ask for (next section), except network access. |
| `network` | The hosts you reach, as names only (`lyrics.example.com`): no scheme, port or path. |
| `isolation` | Leave it out. `"inprocess"` asks to run inside Shirabe with full access (see **The sandbox** below). Needs the 0.2.0 packages or later. Required if you ask for `audio.dsp`. |

Unknown members are ignored. `PluginManifest.Validate()` in the Packaging package lists every broken rule, in sentences.

## The entry class and the plugin's life

The plugin assembly has **exactly one public, non-abstract class** with a public parameterless constructor that implements
`IShirabePlugin`. The `ShirabePlugin` base class does that for you.

- `StartAsync(host, ct)` runs once after the user has switched the plugin on. **Do not block**: register providers, declare
  settings, subscribe to events and return. A start that takes more than about ten seconds is cancelled.
- `DisposeAsync()` is how the plugin stops: when the user switches it off or reloads it, and when Shirabe closes.
- **End everything you start.** Your process is ended after you stop, so clean up in `DisposeAsync`, not at exit. With full
  access, or in a Flatpak, nothing else may end your work: threads, timers and event subscriptions that outlive
  `DisposeAsync` keep running, and a full-access plugin then cannot be unloaded until Shirabe restarts. `ShirabePlugin` helps: `StoppingToken` is cancelled as the plugin stops,
  `OnStopAsync` is where you end your own work, and handlers added through `Listen(...)` or the `When...` methods
  (`WhenPlaybackChanges`, `WhenQueueChanges`, `WhenSettingChanges`, `WhenButtonClicked`, `WhenLanguageChanges`,
  `WhenPermissionsChange`) are removed for you.
- After the plugin stops, every member of the host throws `ObjectDisposedException`.
- Your plugin runs in a process of its own (inside Shirabe only with full access), never on the interface or audio thread.
  Events arrive one after the other in order, but you may be called from different threads, so protect shared state.

## What the host offers (`IPluginHost`)

| Member | Use |
|---|---|
| `Permissions` | `IsGranted(id)` and a `Changed` event. The SDK adds `Require(id)` and `WaitForGrantAsync(id)`. |
| `Playback`, `Queue` | The player and the play queue (below). |
| `Settings` | Declare settings Shirabe draws on your plugin's page (below). |
| `Secrets` | Secure storage for you alone: `GetAsync`, `SetAsync`, `DeleteAsync`. Needs `secrets`. |
| `Http` | An `HttpClient` for web requests (below). |
| `DataFolder` | A folder that exists and belongs to you. No permission needed. Keep your own files here. |
| `Language`, `LanguageChanged` | The interface language as a tag, `en` or `uk-UA`. Translate your own texts. |
| `Log(text)` | Writes to your plugin's **Activity** list and to the debug console. |
| `Notify(text)` | A message inside Shirabe. Needs `notifications`; ignored without it. |
| `Register(provider)` | Offers a lyrics, cover or metadata provider, or (only with full access) a sound effect: `Register(IDspProcessorFactory)`. |

A song is a `TrackInfo`: title, artists, album, duration. **There is deliberately no file path or media address.**

## Permissions

The user answers each one, and the answer is checked **on every call**, so a switch takes effect at once. A call without its
permission throws `PermissionDeniedException`. A provider without its permission is simply never asked.

| Id | Needed for |
|---|---|
| `lyrics.provide`, `cover.provide`, `metadata.provide` | Being asked by the matching provider |
| `playback.observe` | `Playback.GetSnapshotAsync` and the `Changed` event (without it, none are raised) |
| `playback.control` | Play/pause, next, previous, seek, volume |
| `queue.read` | `Queue.GetAsync` and its `Changed` event |
| `queue.edit` | Jump, remove, move, clear upcoming |
| `secrets`, `notifications` | `Secrets`, `Notify` |
| `audio.dsp` | Being asked for a sound effect (below). Needs `"isolation": "inprocess"` in the manifest, or the manifest is refused. |
| `network:<host>` | Reaching one host with `Http`. Not listed under `permissions`: put the host in `network`. |

Ask only for what you use; the user reads the list before switching you on. A user may say no to anything, so write the plugin
to cope: check `IsGranted`, or wait with `WaitForGrantAsync`.

## Providers

Shirabe asks; you answer. Every call can be cancelled and gets **about ten seconds**. A provider that throws, returns null or
takes too long has "nothing to offer" for that song, and the reason goes into your **Activity** list. Do not keep what you
return: Shirabe decides what is stored.

```csharp
Host.Register(new MyLyrics());   // implements ILyricsProvider
```

| Provider | You return | Rules |
|---|---|---|
| `ILyricsProvider.FindAsync(track, ct)` | `LyricsText(text, attribution?)` | LRC, TTML or plain text; Shirabe tells them apart by content. Asked only while the lyrics panel is open and only for songs with no lyrics of their own. Never saved. The `attribution` is shown to the user. |
| `ICoverProvider.FindAsync(track, ct)` | `CoverLink(url, sha256?)` | You give an **address**, Shirabe downloads it: `https`, on a host the user allows you (list it under `network`), an image, at most 10 MiB. With a `sha256` (64 hex characters), a picture that differs is thrown away. |
| `IMetadataProvider.FindAsync(track, ct)` | A list of `MetadataCandidate(title, description?, documentJson)` | Best first, up to 20 are used. `documentJson` is one [[Metadata Standard]] document whose layer is `community`. Shirabe validates it and refuses anything else. All results of one search together may be 1 MiB; those that do not fit are left out. The user sees a preview and must apply it. |

Lyrics and covers: only offer what you may. Public services and your own server are fine, but a site's terms decide whether
you may use it this way, and copyrighted lyrics are not free to share (see the project's copyright rules in `CLAUDE.md`).

## Settings

Declare fields in `StartAsync`; Shirabe draws them on your plugin's card and keeps the values.

```csharp
await Host.Settings.DeclareAsync([
    SettingFields.ServerAddress("server", "Server", "Where your lyrics are."),
    SettingFields.Bool("fast", "Use the fast mode", @default: true),
], cancellationToken);

var address = await Host.Settings.GetServerAddressAsync("server");
var fast    = await Host.Settings.GetBoolAsync("fast", fallback: true);
WhenSettingChanges((_, e) => Host.Log($"{e.Key} changed"));
```

Kinds: `Text`, `Secret`, `Bool`, `Number`, `Choice`, `Button`, `ServerAddress`. Keys are letters, digits, `-`, `_` and `.`.
Values are text (numbers with the invariant culture). A `Secret` setting is not read with `Settings.GetAsync`: read it with
`Host.Secrets` under the field's key. A `Button` raises `ButtonClicked`. If you translate your labels, declare the fields again
when `LanguageChanged` is raised; values the user set are kept.

A `ServerAddress` setting adds that address's host to your network permissions, **off until the user allows it**, so your
manifest does not need to know it. `http` addresses work only after Shirabe shows the user a warning.

## Web requests

Use `Host.Http` for requests. It sends only to `https` addresses on hosts the user allowed (plain `http` only for a typed
server address the user accepted), checks every redirect again, and throws `PermissionDeniedException` when refused. Set a
`User-Agent`; public services such as MusicBrainz ask for one with a contact address.

In the sandbox this client is your **only way to the network**: your own `HttpClient`, sockets and WebSockets reach nothing. A
request body may be at most 512 KiB, at most 16 responses may be open at once (read them to the end or dispose them), and the
headers of an answer must arrive within 100 seconds.

## Playback and queue

```csharp
WhenPlaybackChanges((_, e) => Host.Log($"{e.Reason}: {e.Snapshot.Track?.Title}"));
```

`PlaybackChanged` gives a `PlaybackSnapshot` (track, state, position, duration, speed, volume) and a reason: `Loaded`, `Paused`,
`Resumed`, `Seeked`, `Stopped`. **While playing the position does not raise events**: work it out from the snapshot's position and
the time of the event. `Loaded` also arrives when the same song starts again.

The queue is a list of `QueueEntry` (an opaque id, the track, and whether it is current) in play order, including songs already
played. `JumpAsync`, `RemoveAsync` and `MoveAsync(id, newIndex)` return false when the entry is gone; the current song cannot
be removed, and moving entries never interrupts it.

## Sound effects (DSP)

> [!NOTE]
> Needs the **0.5.0** packages (0.4.0 for `LatencyFrames`, 0.3.0 for the rest; before 0.5.0 the analyzer did not ask for `AggressiveOptimization`). A plugin with effects must run inside Shirabe
> (`"isolation": "inprocess"`, with the user's full-access answer) and ask for `audio.dsp`: the effect runs on the audio thread, inside
> the output device's callback, and a sandboxed runner's `Register(IDspProcessorFactory)` throws `NotSupportedException`.

Register a factory, and Shirabe makes a processor from it whenever it needs one (the plugin was switched on, or the processor was
switched off for failing):

```csharp
public sealed class LowPassFactory : IDspProcessorFactory
{
    public string Name => "Low-pass filter";        // what the user reads, on the plugin's card
    public DspStage Stage => DspStage.Character;    // Input, PreProcessing, Character, Dynamics, Spatial, PostProcessing
    public IDspProcessor Create() => new LowPass();
}
```

Within a stage, effects run in the order of the user's plugins, after Shirabe's own. An `IDspProcessor` has:

| Member | Rules |
|---|---|
| `Prepare(DspFormat, maxFrames)` | Once, on a thread that may block. Allocate every buffer here. |
| `Process(Span<float> interleaved)` | On the audio thread, once per block, in place. At most `maxFrames * Channels` samples, whole frames. **Marked `[RealTimeSafe]`.** |
| `Reset()` | After a jump (seek, stop, a new song): forget earlier sound. On the audio thread, so also **`[RealTimeSafe]`**. |
| `LatencyFrames` | How many frames you delay the sound by (a lookahead, a linear-phase filter). Read once, after `Prepare`. Default 0. Shirabe takes it off the playback position so the lyrics stay in step with what is heard. |
| `Dispose()` | Off the audio thread, once the audio thread can no longer reach you. |

To change something while playing (a setting, say), write a `volatile` field that `Process` reads. Do not rebuild the processor.

**What is checked.**
- **At build:** `Shirabe.Plugins.Sdk` brings an analyzer. In a `[RealTimeSafe]` method you may call only other marked methods and a short
  list (`Math`, `MathF`, spans, `Volatile`, `Interlocked`, vectors, number types, `Array.Length` and `Array.Clear`, ...); allocation,
  `lock`, `await`, files, threads and the like are errors that cannot be silenced (ids SHDSP001 to SHDSP006). A marked method with a
  loop must also have `[MethodImpl(MethodImplOptions.AggressiveOptimization)]` (SHDSP007, from the 0.5.0 SDK). The README of the
  [Shirabe.Plugins](https://github.com/zimavi/Shirabe.Plugins) repo has the whole table. Code from a library you checked by hand goes in a
  wrapper marked `[RealTimeTrusted("why")]`; the reason is required (SHDSP008).
- **At load:** Shirabe refuses a processor whose `Process` or `Reset` lacks the attribute, and says so in your **Activity** list.
  This only checks the mark: a plugin built without the analyzer can mark anything, so it is not security.
- **While running:** a processor that throws is switched off, its block is silent, and the user sees the reason on your card until the
  plugin is reloaded.

**Warm-up.** Before the audio thread uses a processor, Shirabe compiles every `[RealTimeSafe]` method in your assembly and runs a few blocks of
noise through it, then calls `Reset`. So the first block heard is not the one that makes the runtime compile your code. That is
not enough for a **loop**: the runtime first compiles a method quickly (tier 0) and, after about a thousand iterations, compiles it again
on the thread that runs it, which would be the audio thread. `AggressiveOptimization` makes it compile once, fully optimized, so put it
on every marked method that has a loop (the analyzer requires it). Do not depend on thread-local state: the warm-up runs on another
thread (SHDSP006).

**Limits.** An effect that allocates nothing can still be paused by a garbage collection another thread starts, so write for short
blocks and do not expect hard real-time. A delay in the effect's *tail* is not played out when a song ends.

## Samples

Small, working, and copy-friendly, in [`samples/`](https://github.com/zimavi/Shirabe.Plugins/tree/master/samples):

| Sample | Shows |
|---|---|
| `NowPlayingFile` | Playback events and controls, settings. Writes the playing song to a text file. |
| `OwnServerLyrics` | A lyrics provider, a server-address setting, web requests. |
| `CoverArtArchive` | A cover provider for a public service. |
| `MusicBrainzMetadata` | A metadata provider that builds community documents with their provenance. |
| `LowPass` | A sound effect: a factory and a one-pole filter, with the cutoff as a setting. Runs in the app (`audio.dsp`). |

## Testing and debugging

- Add the build folder as a developer folder, then **Reload** after each build.
- Read the **Activity** list on your plugin's card. Refused answers (a bad document, a cover that is not `https`) are explained
  there. In a Debug build the same lines go to the console ([[Dev Getting Started]]).
- Try with every permission switched off, then on one by one, while a song plays.
- Work on a **separate library** (`SHIRABE_LIBRARY_DB`, see [[Your Library and Your Data]]), and note that plugin secrets are in
  the system's credential store, shared with your real profile. Remove the plugin with *delete what it saved* when you are done.
- On Linux, install `bubblewrap`. On macOS there is no sandbox yet: press **Run without a sandbox...** on your card.
- **A debugger cannot attach to a sandboxed plugin**, because the sandbox switches .NET diagnostics off. To debug, add
  `"isolation": "inprocess"` to the developer folder's `plugin.json`, allow full access, and attach to Shirabe. Take the line out
  again, and test in the sandbox, before you publish.
- If you ship with full access, check that **Off** really unloads you: if the card says *Restart Shirabe to finish*, something
  of yours is still running.

## The sandbox

Each plugin runs in a process of its own that the system restricts ([[Plugins]] says how on each system). Write for it:

| | In the sandbox |
|---|---|
| Files | You can write `Host.DataFolder` and read your own files. The user's other files are out of reach. |
| Network | Only `Host.Http`, to hosts the user allowed. |
| Other programs | Do not count on starting them. On Windows you cannot; on Linux they run inside the sandbox. |
| Secrets | Only `Host.Secrets`; the system's secure storage is out of reach. |
| Environment | Do not count on environment variables. |
| Size | On Windows at most 512 MiB of memory. One message to Shirabe, such as a provider's answer, at most 1 MiB. |

A user whose system has no sandbox may let you run without one. The host's members behave the same there.

**Full access.** If your plugin cannot work like this, put `"isolation": "inprocess"` in `plugin.json`. It then runs inside
Shirabe with the same access as Shirabe, so **the permissions cannot hold it**, and it can crash the app. It does not start until
the user accepts a warning, and **every new package you publish is asked about again**. Ask only if there is no other way, say why
in your description, and say what you send where.

Plugins are not signed yet.

## Not available (yet)

Sound effects in the sandbox, reading the audio (a visualizer) from a sandboxed plugin, an effect that reports changing latency, media sources, a window or controls of your own, reading or writing the library, files outside your data folder, plugins that
depend on plugins, an installer from a link, and a catalogue. Ideas are welcome as issues.
