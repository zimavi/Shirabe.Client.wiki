# Dev: Architecture

The big picture in five minutes.

## The projects and who may know about whom

```
Shirabe.Metadata          (the metadata format; a NuGet package from its own repository)
        ^
Shirabe.Core              (interfaces and small shared types)
   ^        ^        ^
Shirabe.Audio   Shirabe.Library        (the two engines: playback and the local library)
   ^                ^
   +------ Shirabe.Client ------+      (the UI; knows the interfaces and builds the engines)
                    ^
           Shirabe.Client.Desktop      (starts the UI)
```

The arrows point from a project to what it uses. Plugins add two projects, left out of the picture: `Shirabe.PluginHost`
(used by the client) and `Shirabe.PluginRunner` (the program a plugin runs in), see [[Dev Plugin Host]]. The rule that
matters:

> **`Shirabe.Core` has the interfaces, and nobody above it depends on how they are implemented.**

For example, the UI talks to `IAudioPlayer`, not to Hibiki; to `ILibrary` and `IDocumentStore`, not to SQLite. So:

- the audio engine can be replaced (it has been replaced once already);
- a remote library can sit next to the local one later, as the project brief wants;
- the UI's logic can be **tested with fakes**, with no sound card and no database.

## The pieces in Core

| Interface | What it is for | Today's implementation |
|---|---|---|
| `IAudioPlayer` | Load, play, pause, seek, release, speed and effects | `HibikiAudioPlayer` (Audio) |
| `IAudioOutput` | List and choose output devices | `HibikiAudioPlayer` (Audio) |
| `IReplayGainSource` | Loudness tags of a song | `ReplayGainReader` (Library) |
| `IMediaSource` / `MediaSources` | Open a song's bytes as a stream (a file now, maybe a URL later) | `LocalFileSource` |
| `ILibrary` | The list of songs | `LocalLibrary` |
| `IFolderScanner` | Scan a folder into the library | `LocalLibrary` |
| `IMetadataStore` | Your own custom fields | `LocalLibrary` |
| `IFileTags` | Read everything in a file's tags | `LocalLibrary` |
| `IDocumentStore` | Documents with a song: read, apply, write to a file | `LocalLibrary` |
| `IArtworkLinks` | Download a linked cover | `LocalLibrary` |
| `ILyricsSource` | Find lyrics for a song | `LocalLyricsSource` (Library) |
| `IPlaylistStore`, `IPlaylistFiles` | Playlists, and their M3U import and export | `LocalLibrary` |
| `IPlayHistory` | The listening history | `LocalLibrary` |

The client has a few interfaces of its own in `Services`, for things that differ by platform or build: `ISecretStore`
(Windows Credential Manager, macOS keychain, Linux Secret Service), `IMediaCentre` (system media controls on Windows and
macOS; Linux has `Mpris`), `IReleaseSource` and `ISelfUpdater` (updates).

`LocalLibrary` is one class in several files (`LocalLibrary.cs`, `.Metadata.cs`, `.Documents.cs`, `.Playlists.cs` and more) that implements
several of these interfaces, because they all work on the same database.

## Where everything is wired

There is **no dependency injection container**. One method builds the app: `Shirabe.Client/App.axaml.cs`. In short:

1. Load `AppSettings` and the themes.
2. `CreateMainViewModel` creates the audio engine and the `PlayerViewModel`, opens the `LocalLibrary` (if it cannot be
   opened, the player still works), and builds the `SongsViewModel` and the `MainViewModel`.
3. `Appearance` applies the theme. The window is created with the `MainViewModel` as its data context.
4. Optional services subscribe to the player and to the settings: `DiscordPresence`, `LinkedCovers`, `SessionStore`, and
   `Scrobbler` (only in builds with a Last.fm key). `UpdateNotifier` asks once at startup, using the release source the
   desktop head provides.

If you want to know "who creates X?", look there first. It reads top to bottom.

A few services are created and then forget about: `_ = new LinkedCovers(playerViewModel, settings, library)`. They subscribe to
events in their constructor and live as long as the player does.

## The data flow of three everyday things

**Playing a song.** The songs list calls `PlayerViewModel.PlayAsync(track)`. The view model asks `MediaSources` for a source,
asks the `IAudioPlayer` to load it, sets its own properties (title, artist, cover, duration), raises `TrackLoaded`, and plays.
A 100 ms timer in the main view calls `RefreshPosition()` so the slider moves. See [[Dev Playback]].

**Scanning a folder.** `SongsViewModel` calls `IFolderScanner.ScanFolderAsync`. `LocalLibrary` walks the files, reads tags with
ATL (inside `TagReader`), creates or updates recordings, artists and releases, reads sidecar files and embedded documents,
and marks vanished files as missing. See [[Dev Library and Database]].

**Showing lyrics.** The `LyricsViewModel` hears `TrackLoaded`, asks the `ILyricsSource` for lyrics, and exposes lines. The
view calls `Tick()` on every frame while a song plays, and the view model works out which line and word is current from the
engine's clock. See [[Dev Lyrics Engine]].

## Threads

The UI thread owns view models. Events from the audio engine can arrive on other threads, so view models use
`OnUiThread(...)` (in `ViewModelBase`) to hop back. In unit tests there is no UI thread, and `OnUiThread` just runs the action
immediately. That is why tests of view models need no special setup. See [[Dev Views and View Models]].

## Principles the structure serves

- **Local first**: a song is a `Recording` with one or more `MediaSource`s, each with a *URI*, not a path, so a remote source
  needs no database change.
- **Stable identity**: songs have GUID v7 ids; names and paths are never identity.
- **Layers of information**: what comes from files, from the artist or community, and what is yours are kept apart.
- **Fail soft**: a missing audio library, a broken library file, an unreadable theme or lyrics file shows a message or is
  skipped. It does not stop the app.

Next: [[Dev Views and View Models]].
