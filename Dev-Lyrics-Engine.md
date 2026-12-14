# Dev: Lyrics Engine

The lyrics feature in one article: what the parts are, how a line becomes "current", why it is built like this, and where to
plug in something new. For the user's view see [[Lyrics]].

## The parts

```
 file next to the song (.ttml, .lrc)  \
                                       >-- LocalLyricsSource --> SongLyrics --> LyricsViewModel --> LyricsView
 lyrics in the file's tags (ATL)      /       (Library)           (Core)            (Client)          (Client)
```

| Piece | Where | Job |
|---|---|---|
| `SongLyrics`, `LyricLine`, `LyricWord`, `LyricVoice` | `Shirabe.Core/Lyrics` | The data. A line has a start, an optional end, text, optional timed words, an optional background vocal (with its own words) and a voice (first, second, group). |
| `LrcParser` | Core | `[mm:ss.xx]` lines, several stamps per line, `[offset:]`, other tags skipped, word stamps dropped. Text with no stamps is plain lyrics. |
| `TtmlParser` | Core | Apple-style TTML as Better Lyrics writes it: lines, timed words, background vocals, voices from `ttm:agent`, interludes. Refuses a DOCTYPE. |
| `LyricsTimeline` | Core | **`CurrentIndex`** and **`Active`**: which line(s) are being sung at a position. |
| `ILyricsSource` | Core | "Find lyrics for this media URI." |
| `LocalLyricsSource` | `Shirabe.Library` | Looks for `.ttml`, then `.lrc`, then the tags. Timed beats plain. |
| `LyricsViewModel` | Client | Loads on demand, keeps the rows, follows the clock. |
| `LyricsView` | Client | The panel, the frame loop, scrolling. |

## The one idea: position in, state out

> **Which line is current is a pure function of the position.** There are no events to fire, so none can be missed or replayed.

`LyricsTimeline.CurrentIndex(lines, position)` is a binary search: the last line that has started. `Active(...)` adds earlier
lines whose own end has not come yet (lines can overlap). Seeking forward, seeking back, repeat, a restored session: all just
ask the question again for the new position. The same idea is in the metadata format's timeline
([[Metadata Design Decisions]]).

The view model keeps a set of **active rows** and, each time it is asked, diffs it with the new answer: rows that are no longer
sung are marked not current and **reset** (their words go back to empty), rows that are sung are brought up to date. That is
what makes a seek back into an overlap restore both lines.

## From file to lines

`LocalLyricsSource.FindAsync(uri)`:

1. Candidates in order: `<song>.ttml`, `<song>.lrc` (same name, other extension), then the tags (`TagReader.ReadLyrics`: ID3
   SYLT and USLT, Vorbis LYRICS...).
2. The format is judged by **content**: text starting with `<` is TTML, otherwise LRC (or plain if there are no stamps).
3. The first *timed* one wins, else the first that exists. Files over 1 MiB are ignored. Nothing here throws at the UI: a file
   that cannot be read means "no lyrics".

### TTML details worth knowing

- A `<p>` is a line; its `begin`/`end` times are taken as **absolute** song time. Timed `<span>`s inside it are words. Spacing
  comes from the **whitespace between spans** in the file (that is how Apple's files mark where a word ends); `LyricWord.SpaceAfter`
  records it, so a word sung in parts (`Syl`+`la`+`ble`) stays one word.
- `ttm:role="x-bg"` spans are the background vocal: shown in brackets (the file's own are kept, others are added), with their own
  word times if they have them. Inline `x-translation` and `x-roman` spans are skipped.
- Translations and transliterations come from the head (`iTunesMetadata`), one `<text for>` per line's `itunes:key`: the
  first language of each, and one that only repeats the line is dropped.
- A break of **5 seconds or more** between lines (and the time before the first line) becomes a line with no text, `LyricsViewModel`
  shows it as three dots. It looks at the **latest end so far**, so an overlapping line does not fake a break, and it guesses
  nothing after a line with no end.
- `<head><metadata>` agents give the voices: the first person is on the left, any other person on the right, `type="group"`
  (Better Lyrics' "Harmony") in the middle. Better Lyrics' own `composer:` extras are ignored.
- Times: `h:mm:ss.fff`, `mm:ss.fff`, `12.5s`, `1500ms`, `2m`, `1h`. Frame and tick times are refused, not guessed.
- The XML reader refuses DOCTYPEs and resolves nothing external. **Lyrics files are untrusted input.**

## The view model

`LyricsViewModel(player, source, settings)`:

- Loads only **while the panel is open** (and when it opens, and when the song changes), cancelling an older look-up and dropping
  a late answer for a previous song.
- `Lines` is a list of `LyricLineViewModel`; each has `IsCurrent`, word view models with `Progress` (0 to 1), background words,
  `PauseProgress` for break dots, voice flags, `IsPassed` (blurred) and `IsShown`. `CurrentIndex`, what the view keeps in
  place, is the **earliest** line still being sung; `LatestIndex` is the last that started.
- `Tick()` brings everything up to the **engine's clock** (`PlayerViewModel.EnginePosition`). `NeedsFrames` says when the view
  should call it every frame: the panel is open, the lyrics are timed, and the song is playing.
- When it is *not* playing (paused), a seek still moves the line, through `PositionSeconds`. While frames run that 100 ms copy is
  ignored, so two clocks can never disagree and flip a line back.
- It reads the settings: text size, background vocals, break markers, blur, translation and romanization, and the
  **highlight delay**, which shifts the clock before the question is asked.
- `SeekToLine` moves playback to a line's start (plain lines and breaks do nothing).

## The view

- **A frame loop**, not a timer: `TopLevel.RequestAnimationFrame`. A timer at background priority is late and uneven when the UI
  is busy, which showed as stepping words (some are only 80 ms long). The loop runs only while something needs it.
- The current line is kept **at the height the user chose**, with a 300 ms glide (cubic ease-out) driven by the same frame loop. It jumps instead
  of gliding when reduced motion is on, when the lyrics are new, or when the line is far away (a seek).
- **Word fill.** Each word is **two plain text layers** in a grid: a dim one below and a bright one above, and the bright one is
  masked by a gradient (`WordFillConverter`) that follows `Progress`.

### Lessons that cost time

Please read these before changing the fill or the timing.

- **Do not put a gradient brush on the text itself.** Skia draws gradient text through another glyph path, so characters showed
  **doubled, with colour fringes** (noticeable in Japanese). The two-layer mask is the fix.
- **A converter returning "no value" leaves the default colour**, which is black. Always return a real brush.
- **Timers jitter, frames do not.** Use the frame clock for anything that follows the music.
- **Overlap is real.** Lines starting before the previous one ends are common in real files (one test file has several). Never
  assume one current line.
- **The engine reports a position a few tens of milliseconds before the sound leaves the device.** That is what the
  *Highlight delay* setting is for.

### Open: macOS drift at changed speed

On one Mac, lyrics were out of sync almost all the time with playback speed control on and **Keep pitch off**. Seen up to version 0.5.0 and not since; the cause was never found. Start by checking
what `IAudioPlayer.Position` reports there against what is heard.

## Adding a lyrics source

Implement `ILyricsSource` (return `null` for "none", never throw to the caller). Today `MainViewModel` takes **one** source
(`lyricsSource:` in its constructor, supplied in `App.axaml.cs`). To add an online provider, write a source that **wraps**
`LocalLyricsSource` and asks the network only when it finds nothing, and put the switch for it in the settings (a new
*Connections* row, see [[Dev Settings Modules]]). Mind the rules of the brief:

- external lyrics can only be used where the provider's **terms allow it**;
- track where the lyrics came from (the panel already shows a source line: `SongLyrics.Source`);
- fetching tells the provider what the person listens to, so it must be optional and explained.

## Adding to the format

New things from TTML (agent names, for instance) mean: parse them in `TtmlParser` into new optional members of `LyricLine`, expose
them on `LyricLineViewModel`, show them in `LyricsView`, and add a switch in the lyrics settings.

## Tests

`LyricsParserTests.cs` (LRC, TTML, timeline), `LocalLyricsSourceTests.cs` (real files, including lyrics written into MP3 and
FLAC tags with ATL), `LyricsViewModelTests.cs` (the view model with a fake source and `FakeAudioPlayer`), `WordFillConverterTests.cs`,
`LyricsSettingsTests.cs`. The view model tests drive the clock with a small helper that sets the fake engine's position and calls
`Tick()`. See [[Dev Testing]].

Next: [[Dev Testing]].
