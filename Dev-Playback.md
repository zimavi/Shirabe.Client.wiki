# Dev: Playback

How a song gets from a file to your ears, and how the player bar stays in step with it.

## The pieces

| Piece | Where | Job |
|---|---|---|
| `IAudioPlayer` | `Shirabe.Core/Playback` | What any engine must do: load, play, pause, stop, seek, release, volume, speed, gain and effects, and tell you its state and position. No UI types. |
| `IAudioOutput` | `Shirabe.Core/Playback` | Output devices, and what the device and the loaded file run at. |
| `BassAudioPlayer` | `Shirabe.Audio` | The implementation, on [BASS](https://www.un4seen.com/) through ManagedBass. |
| `IMediaSource`, `MediaSources`, `LocalFileSource` | `Shirabe.Core/Media` | Open a song's bytes as a stream, from a **URI**. Only `file:` addresses exist for now. |
| `PlaybackQueue` | `Shirabe.Core/Playback` | The queue: natural order, shuffled order, repeat mode, next, previous, jump, add. Pure logic, no UI. |
| `PlayerViewModel` | `Shirabe.Client/ViewModels` | Glues the three to the screen: current song, position, volume, shuffle, repeat, error messages. |

The engine never knows about files or the library; it is given a source. The queue never knows about the engine. The view model
connects them. That is why each part is testable alone (see [[Dev Testing]]).

## Loading a song

`PlayerViewModel.PlayAsync(track)` (or the queue's next, previous, jump) ends up in `TryLoadAsync`:

1. `MediaSources.FromUri(track.MediaUri)` gives an `IMediaSource`.
2. `IAudioPlayer.LoadAsync(source)` opens a stream and hands it to BASS through callbacks. The player is left **paused at the start**.
3. The view model sets `Title`, `Subtitle`, `Album`, `ArtworkPath`, `CurrentTrack`, the duration and position, and starts playing.
4. **`TrackLoaded`** is raised, last, with everything already set.

A failure (file moved, not audio) becomes `ErrorMessage` shown in the player bar. It never throws into the UI.

### Why `TrackLoaded` exists

`IsPlaying` is set from a callback that reads the engine's state *when it runs*. When you switch songs while one plays, the
engine goes Playing, Paused, Playing, and by the time the callbacks run it is Playing again, so `IsPlaying` never visibly
changes. Anything that must react to "a song was loaded" (Discord presence, lyrics) subscribes to `TrackLoaded`, not to
`IsPlaying`. This was a real bug.

## Position and time

- The **engine's clock** is `IAudioPlayer.Position`. It is the truth.
- `PlayerViewModel.PositionSeconds` is a **copy** for the slider, refreshed by `RefreshPosition()`, which a 100 ms timer in
  `MainView` calls. It is bound two-way: *a change from the user seeks*; the refresh sets it without seeking (`SetPosition`).
- For anything that needs better than 100 ms (lyrics), read **`EnginePosition`** directly, on the display's frame clock. See
  [[Dev Lyrics Engine]].

## Speed, effects and loudness

- **Speed** (`IAudioPlayer.Speed`, 0.5 to 2). `Position` and `Duration` stay in the song's own time, so seeking and lyrics
  need no conversion. With `KeepPitch` off, the engine only changes the stream's sample rate. With it on, it inserts a BASS_FX
  tempo stage, remaking the stream at the same position (a tiny gap). The stage is only there when needed because it alters
  samples slightly even at 1x.
- **Reverb and equalizer** are BASS_FX effects. `SupportsEffects` is false when the library is missing, and the UI greys
  them out.
- **Normalization** is `IAudioPlayer.Gain`, worked out from ReplayGain tags when a song loads. It never boosts past the peak.
- Effect changes are heard after BASS's buffer, about half a second.

**Sound effects from plugins** join the same engine chain as the built-in ones, after them within a stage. See [[Dev Plugin Host]]
(how they get there) and [[Dev Writing Plugins]] (what a plugin may do). `Position` already subtracts what such an effect says it delays
the sound by.

## Letting go of a file

An open song is an open file, and Windows will not let anything write to a file that is open. The Studio's *Write into the
audio file* needs to. So:

- `IAudioPlayer.Release()` closes the loaded file (state becomes stopped, nothing loaded).
- `PlayerViewModel.WithFileReleasedAsync(recordingId, action)` releases the file for the duration of an action **if that song is the
  one loaded**, then loads it again, seeks back and plays on if it was playing. It does this even if the action fails.
- `PlayerAwareDocumentStore` wraps the library's document store with exactly that, and is what Studio is given.

If you add another feature that writes to audio files, go through the same wrapper.

## The queue

`PlaybackQueue` keeps two lists: the order things were queued in and the play order (the same, or a shuffle of it). Turning
shuffle off restores the natural order around the current song. The view model exposes a snapshot (`QueueItems`) that is
replaced whenever the queue changes, and the queue panel binds to it.

## Services that listen to the player

They are created in `App.axaml.cs` and subscribe in their constructors:

- `SessionStore`: remembers the last song, position, volume, shuffle and repeat in `session.json` (after a short pause, so
  dragging the volume does not write a file per pixel) and restores them paused at startup.
- `DiscordPresence`: sets the Discord card on `IsPlaying`, repeat, seek and `TrackLoaded`.
- `LinkedCovers`: downloads a song's linked cover when the song is loaded.
- `Appearance`: reads the cover to tint the accent.
- `Scrobbler`: ticked once a second; `ScrobbleTracker` (Core) decides when a listen counts, and the result shows in the
  title bar.

## Adding to the engine

New playback features (crossfade, gapless) belong on `IAudioPlayer` first, with `BassAudioPlayer` as one
implementation and `FakeAudioPlayer` (in the tests) updated so every test still compiles. Keep BASS out of `Shirabe.Core` and out
of the UI.

Remember the licence: BASS is free for non-commercial use only, and there must be **no donation or supporter features** inside the app.

Next: [[Dev Metadata in Code]].
