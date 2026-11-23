# Troubleshooting

## "Could not start the audio engine"

Shirabe plays sound through the BASS library, which is not stored in the repository. The first build downloads it from its
website into the `native` folder. If you were offline or the download was blocked, you get this message instead of sound.

Fix: connect to the internet and build again. Or put the file in yourself; the details are in `native/README.md`
(for Windows: `bass.dll`, 64-bit, into `native/win-x64`).

## My folder shows no songs

- Only these types are scanned: mp3, flac, ogg, oga, opus, wav, m4a, aac, wma, aiff, aif.
- A file that is not really audio, or is damaged, is skipped. The scan message says how many "could not be read".
- A song whose file was moved or deleted stays in the library marked as missing and disappears from the list. Add the folder
  again to find it in its new place.

## "Cannot play ...: the file was moved or deleted"

The library remembers where a file *was*. Add the folder again.

## No lyrics appear

1. Is the lyrics panel open (the speech-bubble button)? Lyrics are only looked up while it is.
2. Does the file have **exactly the song's name**, with `.lrc` or `.ttml`? `Song.flac` needs `Song.lrc`, in the same folder.
3. Is it saved as UTF-8? Other encodings come out garbled.
4. Is it a real TTML file? A broken one is silently ignored. Studio cannot check lyrics files, but opening the file in a
   browser will show if the XML is broken.
5. The panel says "No lyrics for this song" and tells you where they can go: that is also the answer if nothing was found.

## The highlight comes too early or too late

*Settings → Lyrics → Highlight delay.* Raise it if the words light up before you hear them, lower it if after. A small
positive number such as 50 to 150 ms is typical.

## The lyrics jump or look doubled

That should not happen any more. If you see it, please report it with a screenshot and the song name.

## Discord shows nothing

- Is the Discord program running (not only the website)?
- Is *Settings → Connections → Show what I'm listening to* on?
- The card appears once a song is **playing** (a song that was only loaded, for example the one restored at startup, shows
  nothing until you press play). Pausing changes the small picture to "paused".
- Discord does not show your own buttons to you; other people see them.

## "Writing failed" when saving a tag from Studio

- If the file is open in another program (a second player, a previewer), close it there. Shirabe lets go of its own copy
  of the song while it writes.
- The file is left as it was whenever writing fails. The message says so.
- A read-only file cannot be written: change its properties, or use *Save as sidecar* instead.

## Settings look reset

An unreadable `settings.json` is replaced by the defaults the next time you change something. Your library is separate and
is not affected.

## I need more information

Run Shirabe from your IDE or with `dotnet run` in a **Debug** build. Every exception, and everything the tag reader complains
about, is written to the console there. See [[Dev Getting Started]].
