# Dev: Getting Started

## What you need

- The **.NET 10 SDK**.
- Windows is the only platform the app has been run on. Everything except playback tests should build anywhere.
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

The BASS library is not in git. **The build downloads the one for your platform** the first time it is missing and puts
it in `native/<platform>/`; a small file, `build/BassNative.props`, then copies it next to the app. If you are offline you
get a warning and the app says "could not start the audio engine"; the tests that need sound are skipped. Details are in
`native/README.md`.

## The folders

| Folder | What lives there |
|---|---|
| `Shirabe.Metadata` | The metadata format: documents, validation, templates. No dependencies. |
| `Shirabe.Core` | Interfaces and small shared types: `IAudioPlayer`, `ILibrary`, `ILyricsSource`, ... |
| `Shirabe.Audio` | `BassAudioPlayer`: playback. |
| `Shirabe.Library` | `LocalLibrary`: SQLite, scanning, tag reading, lyrics from files. |
| `Shirabe.Client` | The UI: view models, views, styles, services (settings, themes, Discord). |
| `Shirabe.Client.Desktop` | A tiny program that starts the UI on a desktop. |
| `Shirabe.Tests` | xunit tests. |
| `build/` | MSBuild helpers. |
| `native/` | Downloaded audio libraries (git-ignored). |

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

`%LOCALAPPDATA%\Shirabe` (database, settings, session, themes, cover cache). To use another place, set the environment
variable `SHIRABE_LIBRARY_DB` to a path like `D:\Scratch\library.db` before starting; settings and themes follow it.

## Next

[[Dev Architecture]]
