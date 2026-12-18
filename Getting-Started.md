# Getting Started

This page takes you from nothing to music playing.

## What you need

- **Windows** (64-bit), **Linux** (x86-64) or **macOS** 15 or later (Apple silicon).
- Nothing else: the downloads bring everything they need. (To build from source instead, see [[Dev Getting Started]].)

## Install

Download from the [releases page](https://github.com/zimavi/Shirabe.Client/releases). This wiki describes the current
source, so some of it may be newer than the latest release.

### Windows

Run `Shirabe-win-Setup.exe`, or use `Shirabe-win.msi` if you prefer an installer with pages. The files are not signed, so
Windows may show a SmartScreen warning: **More info → Run anyway**.

> Your library is kept apart from the app, in `%LOCALAPPDATA%\ShirabeData`, and uninstalling leaves it there. Versions
> 0.1.0 to 0.2.0-beta.2 kept it inside the app's own folder: before you install over one or uninstall it, see
> [[Troubleshooting]].

### Linux

| File | How |
|---|---|
| `Shirabe.AppImage` | `chmod +x Shirabe.AppImage`, then run it |
| `.deb` | `sudo apt install ./Shirabe-<version>-linux-x64.deb` |
| `.rpm` | `sudo dnf install ./Shirabe-<version>-linux-x64.rpm` |
| `.tar.gz` | Unpack it and run `Shirabe/Shirabe` |

The `.deb` and `.rpm` pull in `fontconfig` and `libsecret`. With the other two, have them installed yourself (most desktops
do). `libsecret` and a keyring are only needed to remember a Last.fm sign-in.

### macOS

1. Open `Shirabe-osx-arm64.dmg` and drag **Shirabe** into **Applications**.
2. Open it once. macOS blocks it, because the app is not signed by a registered developer.
3. Go to **System Settings → Privacy & Security** and press **Open Anyway**. You only do this on the first launch.

If macOS says the app is *damaged*, see [[Troubleshooting]].

After an update, macOS may ask for your password before Shirabe can use your saved Last.fm sign-in again. See
[[Troubleshooting]].

## Add your music

1. Click **Songs** in the sidebar.
2. Click **Add folder** and choose the folder with your music (subfolders are included).
3. Wait for the scan. Shirabe reads the tags of every file and shows your songs in a list.

You can add more folders later, and adding the same folder again just updates it: new files appear, files you removed are
marked as missing, and nothing you wrote yourself is lost.

## Play

- **Double-click** a song, or select it and press **Enter**.
- Hover over a song's cover and click the play button.
- **Right-click** a song for *Play*, *Play next*, *Add to queue* and *Properties*.
- The bar at the bottom has previous, play/pause, next, shuffle, repeat, the position slider and the volume
  (click the speaker to mute, scroll over the slider to change it; the step is in [[Settings]]).
- The queue button on the right shows what is coming up. The speech-bubble button next to it shows the [[Lyrics]].
- Keyboard shortcuts move you around and control playback; see and change them in [[Settings]].

Shirabe remembers the last song, its position, the volume, shuffle and repeat, and brings them back the next time you start it
(you can turn that off in [[Settings]]).

On Windows and macOS, closing the window leaves Shirabe playing in the tray; **Quit** from the tray icon ends it. On Linux
closing the window quits. Either can be changed in [[Settings]].

## Watch a video

In versions after 0.6.1, immersive mode (press **F**) shows a **Song | Video** switch for a song that has a video.
Shirabe looks, in this order, for:

1. a file with the **same name as the song** next to it (`Song.flac` and `Song.webm`; also `.mkv`, `.mp4`, `.m4v`,
   `.mov`, `.ogv`);
2. video inside the song's own file;
3. a link in the song's metadata ([[Metadata Format in Plain Words]]). It is downloaded when you choose Video, and the
   cover stays up until it has arrived.

**Which videos play:** VP8, VP9, AV1 and Theora everywhere. H.264, which most `.mp4` music videos are, and H.265 play on
Windows and macOS with the system's own decoders (see *Settings → Codecs*). On Linux they play with the FFmpeg that is
installed on your computer, if its build has them. On Linux and Windows you can also choose the folder of your own FFmpeg
(6.1 or newer) under *Settings → Codecs → H.264 and H.265 video → Use my own FFmpeg*; it takes effect after a restart if
another FFmpeg was already in use. You hear your audio file, never the video's sound, so the video should start where the
song starts. The speech-bubble button shows the lyrics as a caption over the picture.

## Other ways to play something

- **Drop an audio file** onto the Home page to play it without adding it to your library.
- Start Shirabe with a file name (`Shirabe.exe "C:\Music\song.mp3"`) to play it, or with a `.shirabe.json` file to open it in
  [[Song Details and Studio]].

## Next

- [[Lyrics]]: put words next to your songs.
- [[Settings]]: pick a theme, tune the sound.
- [[Your Library and Your Data]]: where everything is kept.
