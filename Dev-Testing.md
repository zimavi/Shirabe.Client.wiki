# Dev: Testing

Shirabe is built so that most of it can be tested **without a window, a sound card or a real music folder**. There are 700+
tests and they run in well under a minute.

## Running

```
dotnet test                                          # everything
dotnet test --filter-class "*LyricsViewModelTests"   # one class
```

The tests use **xunit v3** with the Microsoft Testing Platform runner (`global.json`). Test names are **sentences** that say what
should happen, for example `A_line_that_starts_while_the_previous_one_is_still_sung_leaves_both_current_and_both_filling`. When
a test fails, the name should already tell you what broke.

## What kind of test to write

| You changed... | Test it with |
|---|---|
| Pure logic (parsers, the queue, the timeline, the validator) | Plain unit tests, no setup. |
| A view model | The view model with **fakes** for what it depends on (below). |
| The library, scanning, documents | A **real SQLite database** in a temporary folder, and real small audio files. |
| Playback itself | The real BASS engine (skipped if the native library is missing). |
| Something visual | Run the app and look (see "Trying changes safely"). Tests cannot see a screen. |

## Fakes

In `Shirabe.Tests`, small fakes stand in for the real parts:

| Fake | Replaces |
|---|---|
| `FakeAudioPlayer` | `IAudioPlayer`. Set its `Position`, call `Play()`/`Pause()`, read `Loads`, `Seeks`, `Releases`. |
| `FakeLibrary`, `FakeScanner` | `ILibrary`, `IFolderScanner`. |
| `FakeFolderPicker`, `FakeFilePicker` | The operating system's pickers. |
| `FakeMetadataStore`, `FakeFileTags`, `FakeDocumentStore` | The metadata interfaces. |
| a `FakeLyrics`, `FakeLinks`, `FakeWeb` handler | Lyrics sources, linked covers and the network, inside the tests that use them. |

If you add a member to an interface, the fakes stop compiling. That is intended: update them, so every test still states
exactly what it relies on.

### The pattern for view models

```csharp
public LyricsViewModelTests()
{
    SynchronizationContext.SetSynchronizationContext(null);     // no UI thread: OnUiThread runs inline
    _player = new PlayerViewModel(_audio);                       // a FakeAudioPlayer
    _lyrics = new LyricsViewModel(_player, _source, _settings);
}
```

`SynchronizationContext.SetSynchronizationContext(null)` is the line you will see everywhere. See [[Dev Views and View Models]].

To check that something is **not** done a certain way, build the situation. For example one test uses a small queue-like
`SynchronizationContext` to prove that switching songs while one plays leaves `IsPlaying` unchanged but still raises
`TrackLoaded`.

## Real files and databases

`LocalLibraryTests`, `FileDocumentsTests` and friends:

- create a **temporary folder** per test class (`Path.GetTempPath()` + a GUID) and delete it in `Dispose`;
- copy small **fixture audio files** from `Shirabe.Tests/Fixtures` (tiny, silent, with known tags) into it;
- open `LocalLibrary.Open(...)` on a database file in there;
- call `SqliteConnection.ClearAllPools()` before deleting, or Windows will say the file is still in use;
- use `TestContext.Current.CancellationToken` for async calls.

To test a **migration**, open a library file written by an older schema (the tests recreate one) and check nothing is lost.

For anything that downloads, `LocalLibrary.Open(path, handler)` takes an `HttpMessageHandler`; give it a fake that returns the
bytes you want (see `LinkedArtworkTests`). **Never let a test use the real network.**

For writing into audio files, `WriteDocumentsTests` use real FLAC and MP3 files and cover the failure paths (read-only file, a
file held open elsewhere).

## Tests that need the sound engine

They are in the `[Collection("BASS")]` collection, so they never run in parallel (BASS has process-wide state), and they
skip themselves when the native library is missing:

```csharp
Assert.SkipUnless(IsBassAvailable(), "The BASS native library is missing, see native/README.md.");
```

The engine is started on BASS's "no sound" device, so tests make no noise.

## Tests tied to a platform

`WindowsSecretStoreTests`, `MacSecretStoreTests` and `LinuxSecretStoreTests` use the system's real secure storage. The Linux one needs a keyring
running. The plugin tests run in the real sandbox, so on Linux they need `bubblewrap` ([[Dev Plugin Host]]). CI runs the tests
on Windows, Linux and macOS, but a test that needs something a CI machine lacks is skipped,
so run those yourself.

## A test that redirects the console

`AtlLogTests` replaces `Console.Error` to read what ATL logged, and is in its own `[Collection("Console")]`. Put any test that
touches global state in a collection of its own.

## Trying changes safely in the real app

Tests cannot see the screen, so you will want to look. Do it **without risking your own music**:

1. Make a **scratch library**: set `SHIRABE_LIBRARY_DB` to a path in a scratch folder before starting
   (`$env:SHIRABE_LIBRARY_DB = "D:\Scratch\library.db"` in PowerShell). Settings and themes follow it.
2. Put **copies** of a few songs in a scratch folder and add *that* folder in the app.
3. If you copy a *real* library database to use as scratch, remember it still points at the real files. Update the addresses
   (`UPDATE MediaSources SET Uri = ...`) so **every song lives in the scratch folder** before you try anything that writes:
   saving a sidecar, writing into a tag, editing fields.
4. When you are done, check that your real music folder has no stray `*.shirabe.json` or `shirabe-backup-*` files.

This is not paranoia. A test run once wrote a sidecar into a real music folder because the scratch database still held the
real paths.

To check lyrics on a file without a library at all, **drop an audio file onto the Home page** (or start the app with the
file's name). The lyrics panel finds `Song.lrc` or `Song.ttml` beside it.

A still screenshot cannot show animation. For fills and scrolling, take a short **burst** of screenshots and look at the series.

## Before you send a change

- `dotnet test` is green.
- New behaviour has a test. A bug fix has a test that **failed before the fix**.
- You looked at it, if it is visual.

More in [[Dev Contributing]].
