# Dev: Getting Started

## What you need

- The **.NET 10 SDK**.
- Windows, Linux or macOS (15 or later). The app runs on all three; most development and testing happens on Windows.
- On Linux, `fontconfig` to run it, and `libsecret` with a keyring if you want the Last.fm sign-in to be kept.
- An IDE you like (Rider and Visual Studio both work), or just a terminal.

## Build, run, test

From the repository folder:

```
dotnet build                                     # builds everything in Shirabe.Client.slnx
dotnet run --project Shirabe.Client.Desktop      # starts the app
dotnet test                                      # runs all tests
```

`dotnet test` uses the new Microsoft Testing Platform runner (set in `global.json`), so you run it from the solution folder
without special flags. To run part of it:

```
dotnet test --filter-class "*LyricsViewModelTests"
```

### The native audio library

The BASS libraries (BASS and its BASS_FX add-on) are not in git. **The build downloads the ones for your platform** the
first time they are missing and puts them in `native/<platform>/`; a small file, `build/BassNative.props`, then copies it next to the app. If you are offline you
get a warning and the app says "could not start the audio engine"; the tests that need sound are skipped. Details are in
`native/README.md`.

### Last.fm keys

A build without an API key has no Last.fm. To include it, copy `build/Secrets.local.props.example` to
`build/Secrets.local.props` (git-ignored) and fill in your own key and shared secret. Both end up inside the built app.

## The folders

| Folder | What lives there |
|---|---|
| `Shirabe.Core` | Interfaces and small shared types: `IAudioPlayer`, `ILibrary`, `ILyricsSource`, ... |
| `Shirabe.Audio` | `BassAudioPlayer`: playback. |
| `Shirabe.Library` | `LocalLibrary`: SQLite, scanning, tag reading, lyrics from files. |
| `Shirabe.Client` | The UI: view models, views, styles, services (settings, themes, Discord). |
| `Shirabe.Client.Desktop` | A tiny program that starts the UI on a desktop, and self-update (`VelopackUpdater`). |
| `Shirabe.Tests` | xunit tests. |
| `build/` | MSBuild helpers. |
| `native/` | Downloaded audio libraries (git-ignored). |
| `packaging/` | Icons, installer art and the Linux and macOS package definitions. |

The metadata format (documents, validation, templates) is the NuGet package
[Shirabe.Metadata](https://github.com/zimavi/Shirabe.Metadata), developed in its own repository.

(There are folders for Android, iOS and the browser, but they are not part of the solution and nothing has been run on them.)

## Look at it running

Start the app with `dotnet run --project Shirabe.Client.Desktop`, open **Songs → Add folder** and pick a folder with a few
songs. Press play, open the lyrics panel, open **Settings**.

> **Careful with your own music.** Some features write next to your songs (sidecar files) or into them (Studio). Use a
> separate library and a **copy** of a few songs while you develop. See [[Dev Testing]], "Trying changes safely".

## Seeing what goes wrong

In a **Debug** build (the default) two things print to the console:

- **Every exception that is thrown**, even ones the code catches and turns into a message. Each line starts with `[Shirabe]`
  and shows the type, the message and the first lines of the stack. Unhandled exceptions are printed in full. The code is in
  `Shirabe.Client/Services/DebugLog.cs` and it is switched on in `Program.Main`. It is compiled out of Release builds.
- **What the tag reader (ATL) complains about**, as `[Shirabe] ATL error: ...` or `ATL warning: ...`. ATL mostly logs
  instead of throwing, so a damaged tag shows up here and nowhere else.

A double-clicked `Shirabe.exe` has no console. Run it from your IDE or `dotnet run` to see the output.

## Where the app keeps its data

`%LOCALAPPDATA%\Shirabe` on Windows, `~/.local/share/Shirabe` on Linux, `~/Library/Application Support/Shirabe` on
macOS (database, settings, session, themes, cover cache). To use another place, set the environment
variable `SHIRABE_LIBRARY_DB` to a path like `D:\Scratch\library.db` before starting; settings and themes follow it.

## Next

[[Dev Architecture]]
