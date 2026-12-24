# Settings

Click **Settings** at the bottom of the sidebar. The list on the left has the pages, the page you picked is on the right.
Every change is saved at once; there is no Save button.

(The lyrics and queue panels slide over the right side of the window. If they are open they cover part of the Settings page,
so close them to reach everything.)

## General

- **Resume last session**: when Shirabe starts, bring back the last song (paused, where you left it), the volume, shuffle
  and repeat. Turn it off to start fresh every time.
- **Keep running in the tray**: closing the window hides it and the music plays on; the tray icon brings it back, and
  **Quit** there ends the app. Off, closing the window quits. On by default on Windows and macOS, off on Linux, where some
  desktops have no system tray.
- **Language**: the system's language or one you pick. Translations are incomplete; the rest stays English.
- **Music folders**: the folders you added. **Rescan** picks up new and changed files; removing a folder from the list
  keeps its songs in the library.
- **Keep the screen on in immersive mode** (on by default).
- **Listening history**: what you played, kept on your computer only. Switch it off, or **Clear history**.
- **White tray icon**: a plain white icon for dark panels and menu bars.

## Audio

- **Output device**: the speakers or headphones Shirabe plays through, with what the device and the current file are
  running at. If the chosen device is missing, the system default plays.
- **Playback speed control** (off by default): adds a speed button to the player bar, with *Slowed*, *Normal*, *Sped up*,
  a 0.5x to 2x slider and a pitch slider in semitones. Off, songs play at normal speed.
- **Keep pitch**: change the speed without changing the pitch. Off, faster also sounds higher (the nightcore effect).
  On macOS see the lyrics note in [[Troubleshooting]].
- **Reverb**: the echo of a room.
- **Gapless playback** (on by default): the next song starts the moment this one ends.
- **Crossfade** (off by default): fades each song into the next, over up to 12 seconds. Songs that follow each other on an
  album are joined without a gap instead.
- **Equalizer** (off by default): parametric. Add bands (peak, shelves, low-pass, high-pass, notch) with their frequency,
  gain and width, and set a preamp. Save your own **presets**, or **Import** a headphone correction from
  [AutoEq](https://github.com/jaakkopasanen/AutoEq) (`ParametricEQ.txt`). Boosting lowers the overall level by as much, so
  that it does not distort.
- **Volume normalization**: *Off*, *By song* or *By album*, from the ReplayGain tags in your files. Files without them play
  as they are.
- **Exponential volume curve**: finer control at low volumes.
- **Volume scroll step**: how far one notch of the mouse wheel moves the volume.

## Codecs

- **H.264 and H.265 video** (Windows and macOS): *Use the system's* (the default) plays them with the decoders of your
  operating system; *Don't play them* leaves them out. Shirabe includes no decoder for either. A change takes effect from
  the next song.
- **Decode video on the graphics card** (on by default). Uses less processor where your card can do it. Windows and macOS
  use it for VP9 and AV1, Windows also for H.264 and H.265 (macOS chooses for itself there). On Linux it applies to H.264
  and H.265 only, through VAAPI or NVIDIA's NVDEC, if your FFmpeg has them. Turn it off if a video looks broken.
- **The lists** say which video and audio formats can be played on this computer, and how to get H.264 or H.265 where
  they are missing. The system's H.264 decoder plays 8-bit video only.

## Appearance

- **Theme**: *Dark*, *OLED* (true black, for OLED screens), and any theme of your own (below).
- **Follow the cover**: tints the accent colour (sliders, the play button, highlights) from the cover of the song that is
  playing, and fades between songs. Off keeps the theme's own accent.
- **Reduce motion**: turns off fades and slides, including the lyrics scrolling. Use it if animation bothers you.
- **Background moves to the music**: in immersive mode, the colours behind the song swell with its sound (*Off*, *Subtle*
  or *Lively*).
- **Christmas mode**: festive colours, snow and quiet sounds, each with its own switch. *Automatic* turns it on from
  1 December to 7 January.

### Your own theme

A theme is a small JSON file. Put it in the `themes` folder inside Shirabe's data folder (see
[[Your Library and Your Data]]; make `themes` if it is not there) and restart Shirabe. It appears in the theme list.

```json
{
  "name": "Midnight Blue",
  "accent": "#5AA9FF",
  "background": "#0B1020",
  "sidebar": "#10172B",
  "surface": "#18213B"
}
```

Only `name` is required. Any colour you leave out comes from the Dark theme. The colours you can set:

| Key | What it colours |
|---|---|
| `accent` | Highlights, the play button, sliders |
| `background` | The window |
| `sidebar` | The sidebar and the bottom bar |
| `surface`, `surfaceHover` | Cards, rows, and what they look like under the mouse |
| `divider` | Thin separating lines |
| `textPrimary`, `textSecondary` | Normal text, and quieter text |
| `track` | The empty part of a slider |

Colours are written `#RRGGBB`. Themes are meant to be dark ones: light themes are not supported yet. A file that cannot be
used is listed under the theme picker with the reason, instead of failing quietly.

## Lyrics

See [[Lyrics]] for what these do.

- **Text size**, in the panel and in immersive mode
- **Background vocals** and **Break markers**
- **Blur sung lines**, in the panel and in immersive mode
- **Emphasize the current line** and **Current line position**
- **Highlight delay**

## Shortcuts

Pick a row and press the new key. **Esc** cancels, **Backspace** removes the shortcut, and a key that is already used is
refused. **Reset all shortcuts** brings back these:

| Action | Windows and Linux | macOS |
|---|---|---|
| Play or pause | not set | not set |
| Seek back / forward 5 seconds | Left / Right | Left / Right |
| Previous / next song | Ctrl+Left / Ctrl+Right | Cmd+Left / Cmd+Right |
| Volume up / down | Ctrl+Up / Ctrl+Down | Cmd+Up / Cmd+Down |
| Mute, shuffle, repeat | M, S, R | M, S, R |
| Lyrics / queue | Ctrl+L / Ctrl+Q | Cmd+L / Cmd+U |
| Home, Songs, Albums, Artists | Ctrl+1, 2, 3, 4 | Cmd+1, 2, 3, 4 |
| Studio / Playlists | Ctrl+5 / Ctrl+6 | Cmd+5 / Cmd+6 |
| Immersive mode / full screen | F / F11 | F / Ctrl+Cmd+F |
| Settings | Ctrl+, | Cmd+, |

**Esc** also closes the lyrics or queue panel. The keyboard's media keys also work while Shirabe is in the
background or hidden, and the song shows in the system's media controls.

## Connections

- **Show what I'm listening to** (Discord): shows the song as a "Listening to" card on your Discord profile while it plays,
  with the title, artist, album and a progress bar, and a small picture for playing, paused or on repeat. Needs the Discord
  program to be running. If the song's metadata has a link, the card gets a button for it (other people see it; you do not).
- **Look up album covers online**: for that Discord card, Shirabe asks your cover plugins, then Apple's iTunes search (it
  sends the artist and album *names* only). If the song's own metadata names a cover, that is used instead.
- **Download linked artwork**: if a song's metadata points to a cover on a website, Shirabe downloads it when the song is
  shown and keeps a copy. The website can see that someone looked. On by default.
- **Download linked videos**: if a song's metadata points to a video on a website, Shirabe downloads it when you choose
  Video for the song, at most 500 MB each. It keeps up to 2 GB and removes those watched longest ago. The website can see
  that someone looked. On by default; a video already downloaded still plays when this is off.
- **Last.fm**: **Connect** opens Last.fm's website, where you allow access; Shirabe never sees your password. While
  connected, **Scrobble what I play** sends the artist, title, album, length and start time of songs you play, and a short
  message in the title bar says how each scrobble went. A song counts if it is longer than 30 seconds and you have heard
  half of it or four minutes. Dropped files and songs without a real artist and title tag are skipped. A scrobble that
  fails (offline, for instance) is not retried later. If a sign-in cannot be stored securely you sign in again after each
  start. Release downloads include Last.fm; builds made without an API key do not.
- **Check for updates**: at startup, asks GitHub whether a newer version is out. In versions after 0.2.0-beta.2, a copy
  installed with the Windows installers, as an AppImage in a folder you can write to, or from the macOS `.dmg` into
  Applications can then **Update** and restart by itself. Other copies are told about the release. **Update channel**
  chooses *Stable* or *Beta* (early test versions), and **Check now** looks at once.

## Plugins

See [[Plugins]].

## About

Version and build (click to copy them into a bug report), licence, links and the components Shirabe is built with.
