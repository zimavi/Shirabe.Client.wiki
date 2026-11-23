# Getting Started

This page takes you from nothing to music playing.

## What you need

- Windows (it has only been run there so far).
- The [.NET 10 SDK](https://dotnet.microsoft.com/download). Shirabe is built from source for now; there is no installer yet.
- An internet connection **once**, the first time you build: Shirabe's audio engine (BASS) is downloaded from its own website.

## Run it

Open a terminal in the project folder and run:

```
dotnet run --project Shirabe.Client.Desktop
```

The first build takes a minute or two. After that it starts quickly.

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
  (click the speaker to mute, scroll over the slider to change it one percent at a time).
- The queue button (bottom right) shows what is coming up. The speech-bubble button next to it shows the [[Lyrics]].

Shirabe remembers the last song, its position, the volume, shuffle and repeat, and brings them back the next time you start it
(you can turn that off in [[Settings]]).

## Other ways to play something

- **Drop an audio file** onto the Home page to play it without adding it to your library.
- Start Shirabe with a file name (`Shirabe.exe "C:\Music\song.mp3"`) to play it, or with a `.shirabe.json` file to open it in
  [[Song Details and Studio]].

## Next

- [[Lyrics]]: put words next to your songs.
- [[Settings]]: pick a theme.
- [[Your Library and Your Data]]: where everything is kept.
