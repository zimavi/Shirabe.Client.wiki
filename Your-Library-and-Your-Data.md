# Your Library and Your Data

Shirabe is built so that your music and your notes stay yours. This page says what it keeps, where, and what it will not do.

## Where things are

Everything lives in one folder:

| System | Folder |
|---|---|
| Windows | `%LOCALAPPDATA%\ShirabeData` (type that into the Explorer address bar) |
| Linux | `~/.local/share/Shirabe` |
| macOS | `~/Library/Application Support/Shirabe` |

Uninstalling on Windows leaves this folder where it is; delete it yourself if you want it gone. Versions 0.1.0 to
0.2.0-beta.2 used `%LOCALAPPDATA%\Shirabe`, the app's own folder: see [[Troubleshooting]] before upgrading from one.

| What | File or folder |
|---|---|
| Your library: songs, albums, playlists, listening history, your own fields | `library.db` (a normal SQLite file) |
| Covers taken out of your songs, covers downloaded for them, and playlist pictures | `artwork\` |
| Videos downloaded from links (2 GB at most) | `video\` |
| Your equalizer presets | `presets\` |
| Your settings | `settings.json` |
| The song that was playing, its position, volume, shuffle, repeat | `session.json` |
| Your own colour themes | `themes\` (see [[Settings]]) |
| Plugins, what they keep, and your answers to them | `plugins\`, `plugin-data\`, `plugins.json` (see [[Plugins]]) |

Want to keep a second library, for example to try things out? Set the environment variable `SHIRABE_LIBRARY_DB` to a path
like `D:\Test\library.db` (any path on Linux and macOS) before starting Shirabe. Settings and themes then live next to that file.

## What a scan does

When you add a folder (or add it again), Shirabe:

- reads the **tags** of every audio file (title, artist, album, track number, cover, ...);
- adds new songs and updates ones that changed;
- marks songs whose files disappeared as **missing**. It never deletes them, because your own notes hang on them. If the
  file comes back, the song comes back;
- looks for a **sidecar file** (`Song.flac.shirabe.json`) and for a `SHIRABE_METADATA` tag in each file, and keeps what it finds.
  See [[Song Details and Studio]].

A rescan **never overwrites** anything you wrote yourself.

## What Shirabe changes in your files

Almost nothing:

- **Your audio files are not touched.** Shirabe reads their tags and never rewrites the title, artist, album or cover.
- The **one exception** is the button *Write into the audio file* in Studio. It adds one tag (`SHIRABE_METADATA`) to the file,
  and only after asking you first. While it works it keeps a copy, and if reading the file back shows anything else changed,
  it puts the original back.
- A **sidecar** (`Song.flac.shirabe.json`) is a separate file next to the song. Shirabe writes one only when you choose
  *Save as sidecar*.

Removing a song from the library never deletes its file. It does erase the song's places in playlists, your own details
about it and its listening history.

## Your own information

You can add your own fields to a song (a mood, where you found it, anything). They are stored in `library.db` and kept apart
from everything that comes from files or from other people:

- a rescan does not touch them;
- a file that arrives with someone else's notes does not overwrite them. Shirabe shows what came with the file and lets you
  decide whether to copy it into your own fields.

## Things that touch the internet

Little, and all of it optional. The switches are in [[Settings]] under *Connections*:

- **Linked covers.** A song's metadata can point to a cover picture on a website. If you allow it, Shirabe downloads that
  picture the first time the song is shown, checks it, and keeps a copy in `artwork\`. The website can see that someone
  looked at it. On by default.
- **Linked videos.** The same for a video that a song's metadata points to, but only once you choose *Video* for the song.
  It is kept in `video\`. On by default.
- **Cover lookup for Discord.** Only if the Discord status is on: asks your cover plugins, then Apple's public iTunes
  search, for a cover picture for the card. iTunes gets the artist and album *names*, never files.
- **Discord.** The status itself only talks to the Discord program on your computer.
- **Plugins.** None are installed by default. One you switch on may send a song's title, artists, album and length to a server
  you allowed it to reach. A plugin you let run without a sandbox or with full access is not held to that. See [[Plugins]].
- **Last.fm.** Nothing is sent unless you connect an account. Then, while scrobbling is on, the artist, title, album, length
  and start time of what you play go to Last.fm. The sign-in is kept in the system's secure storage, never in a file.
- **Update check.** At startup Shirabe asks GitHub for the newest version. On by default. Nothing is downloaded until you
  press *Update*.

Shirabe itself has no accounts, and your music and library are never uploaded.
