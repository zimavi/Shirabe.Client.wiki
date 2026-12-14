# Lyrics

Shirabe shows lyrics in a panel next to the song, and can follow along while the song plays: the line being sung lights up,
and if the lyrics know when each word is sung, every word fills in as it is sung, like karaoke.

Click the speech-bubble button at the bottom right of the player bar to open or close the panel. (It takes the place of the
queue, so only one is open at a time.)

## Giving a song lyrics

Shirabe does not download lyrics. It uses files you already have. There are two ways.

### 1. A file next to the song

Give the file **the same name as the song**, with a different ending:

```
Music/
  Some Song.flac
  Some Song.ttml        <- or Some Song.lrc
```

| File | What it can do |
|---|---|
| `.ttml` | Timed lyrics with the time of **every word**, singers, background vocals. This is what [Better Lyrics](https://composer.betterlyrics.org/) makes, and Apple Music's lyric files. |
| `.lrc` | Timed lyrics, one time per line. Plain text without times works too (then they are shown, but do not follow the song). |

Save the file as UTF-8 (the default in most editors today).

### 2. Inside the song's tags

Lyrics stored in the audio file itself are found too. A tag that contains LRC or TTML text is understood as such.

### Which one wins?

Timed lyrics beat plain ones. If you have several, Shirabe prefers `.ttml`, then `.lrc`, then the tags. The panel says where
the lyrics it shows came from ("Lyrics beside the song: Some Song.ttml").

## What you see

- **Timed lyrics.** The current line is bright, the others dim, and the panel scrolls to keep the current line in place
  (a little above the middle unless you change it). Click any line to jump to it.
- **Translation and romanization.** When a `.ttml` file carries them, buttons in the panel show or hide them.
- **Word by word** (TTML with word times). Each word fills in from left to right while it is sung.
- **Two singers.** A song with two singers puts the second one on the right. A group singing together (a "Harmony" part) is
  in the middle.
- **Background vocals** are shown smaller, in brackets, and fill in on their own timing.
- **Overlapping lines.** When a new line starts before the last one has ended, both stay lit until each is finished.
- **Breaks.** In TTML files, a gap with no singing of five seconds or more (and the time before the first line) shows three dots
  that fill in as the break passes. An empty timed line in an `.lrc` file does the same.
- **Plain lyrics** are just text you can scroll.

## Tuning it

*Settings → Lyrics* has:

- **Text size** (12 to 32 points);
- **Background vocals** on or off;
- **Break markers** on or off;
- **Blur sung lines**, **Emphasize the current line** and **Current line position**;
- a separate text size and blur for **immersive mode**;
- **Highlight delay**: if the highlight comes before you hear the words, raise it; if it comes after, lower it. Sound leaves
  your speakers a little later than the player's clock, so a small positive number often looks right.

*Settings → Appearance → Reduce motion* turns off the gliding scroll and the fades.

## Good to know

- Lyrics are looked up only while the panel is open.
- **macOS, versions up to 0.5.0:** with *Playback speed control* on and *Keep pitch* off, lyrics have been seen out of
  sync almost all the time. Update, or turn Keep pitch on, or speed control off.
- Shirabe does not translate anything itself and has no online lyrics source of its own. A lyrics plugin can add one ([[Plugins]]).
- Shirabe cannot tell you whether you are allowed to use a given set of lyrics. That is up to whoever made the file.

If nothing shows, see [[Troubleshooting]].
