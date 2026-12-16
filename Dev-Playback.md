# Dev: Playback

How a song gets from a file to your ears, and how the player bar stays in step with it.

## The pieces

| Piece | Where | Job |
|---|---|---|
| `IAudioPlayer` | `Shirabe.Core/Playback` | What any engine must do: load, play, pause, stop, seek, release, volume, speed, gain and effects, and tell you its state and position. No UI types. |
| `IAudioOutput` | `Shirabe.Core/Playback` | Output devices, and what the device and the loaded file run at. |
| `IPreloadingPlayer`, `ISoundEffects`, `IAudioLevels`, `IAudioDiagnostics` | `Shirabe.Core/Playback` | Optional abilities: lining up the next song (gapless, crossfade), interface sounds, levels for visuals, dropout counts. |
| `HibikiAudioPlayer` | `Shirabe.Audio` | The implementation, on [Hibiki.Audio](https://github.com/zimavi/Hibiki.Audio): FFmpeg decodes, miniaudio plays, Signalsmith Stretch changes speed and pitch. |
| `IMediaSource`, `MediaSources`, `LocalFileSource` | `Shirabe.Core/Media` | Open a song's bytes as a stream, from a **URI**. Only `file:` addresses exist for now. |
| `PlaybackQueue` | `Shirabe.Core/Playback` | The queue: natural order, shuffled order, repeat mode, next, previous, jump, add. Pure logic, no UI. |
| `PlayerViewModel` | `Shirabe.Client/ViewModels` | Glues the three to the screen: current song, position, volume, shuffle, repeat, error messages. |

The engine never knows about files or the library; it is given a source. The queue never knows about the engine. The view model
connects them. That is why each part is testable alone (see [[Dev Testing]]).

## Loading a song

`PlayerViewModel.PlayAsync(track)` (or the queue's next, previous, jump) ends up in `TryLoadAsync`:

1. `MediaSources.FromUri(track.MediaUri)` gives an `IMediaSource`.
2. `IAudioPlayer.LoadAsync(source)` opens a stream and hands it to the engine. The player is left **paused at the start**.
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

## Video

The picture is separate from the sound and only follows it. `IVideoPlayer` (Core) is implemented by `HibikiVideoPlayer`
(`Shirabe.Audio`) on `Hibiki.Audio.Video`; it reads `IAudioPlayer.Position` as its clock, so seeking and speed need nothing
extra. `PlayerViewModel` loads it with whatever the audio has, and closes it with the audio so that tags can be written.

- **Where a video comes from**, first that has pictures: files beside the song (`LocalVideoSource`), the song's own file,
  then the metadata links (`VideoCache` in `Shirabe.Library`, at most two downloads per song).
- **Nothing is decoded or downloaded unless it can be seen**: `SetActiveAsync` follows immersive mode and the Song | Video
  choice. Loading another song cancels a download.
- `VideoView` draws the newest frame on the display's frame clock.

## Speed, effects and loudness

- **Speed** (`IAudioPlayer.Speed`, 0.5 to 2), `KeepPitch` and `PitchShift` (±12 semitones) belong to the engine.
  `Position` and `Duration` stay in the song's own time, so seeking and lyrics need no conversion.
- **Reverb and equalizer** are processors in the engine's pipeline. The parametric equalizer lowers the whole signal by the
  highest point of its bands (auto preamp), so boosting never clips; `ParametricEq` in Core holds the same filters for the
  headroom and the curve.
- **Normalization** is `IAudioPlayer.Gain`, worked out from ReplayGain tags when a song loads. It never boosts past the peak.
  Each decoded source has its own, so a crossfade keeps both songs at their own level.
- **Gapless and crossfade**: `SetNextAsync` lines up the next song, and `Advanced` says the engine moved on to it.

**Sound effects from plugins** join the same pipeline as the built-in ones, after them within a stage. See [[Dev Plugin Host]]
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

New playback features belong on `IAudioPlayer` (or a small interface of their own) first, with `HibikiAudioPlayer` as one
implementation and `FakeAudioPlayer` (in the tests) updated so every test still compiles. Keep Hibiki out of `Shirabe.Core`
and out of the UI. The engine's commands are asynchronous and the player's members are not, so any `await` of ours inside
them needs `ConfigureAwait(false)`.

Next: [[Dev Metadata in Code]].
