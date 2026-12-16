# Shirabe

Shirabe (シラベ) is a music player for the music you already have. Its idea is simple: **music deserves more than a play button.**

A song is more than a title and an artist. It has people who played on it, words, a cover, a story. Shirabe tries to keep
that next to the listening, and to stay out of your way while it does.

It works fully offline on your own files. No account, no server.

> Shirabe is young. It works and it is used every day, but parts are missing and things still change.
> It runs on Windows, Linux and macOS; Windows gets the most testing.

## I just want to use it

1. [[Getting Started]]: install, add your music, press play.
2. [[Your Library and Your Data]]: what Shirabe keeps, where, and what it never touches.
3. [[Lyrics]]: follow along, word by word.
4. [[Song Details and Studio]]: see what is inside a song, add your own information to it.
5. [[Settings]]: sound, themes, keyboard shortcuts, Discord, Last.fm, updates.
6. [[Plugins]]: add-ons from other people, and what you let them do.
7. [[Troubleshooting]]: when something does not work.

## I am curious about the metadata format

Shirabe has its own small, open format for information about a song (credits, artwork, your own fields, and later a
timeline of what to show while the song plays). It is plain JSON that any program can read and write.

- [[Metadata Format in Plain Words]]: start here.
- [[Metadata Standard]]: the full, exact description.
- [[Metadata Design Decisions]]: why it looks the way it does.

## I want to work on Shirabe

Welcome. The [[Developer Guide]] is a set of short articles that get you from "I cloned it" to "I changed something"
quickly: how it is built, how to add a setting, how the lyrics engine works, how to test, how to write a plugin.

## Where things stand

| Works today | Not yet |
|---|---|
| Scanning folders; songs, albums, artists and playlists; queue, shuffle, repeat | Built-in online lyrics |
| Synced lyrics with word-by-word fill (`.lrc`, `.ttml`), translations from `.ttml`, immersive mode with video | Editing the title, artist and album themselves |
| Song properties, your own fields, Studio | Light themes |
| Gapless playback, crossfade, speed and pitch, reverb, parametric equalizer, volume normalization | A server, accounts, sharing |
| Themes, cover-coloured accent, keyboard shortcuts, partly translated interface | The timeline that changes the display during a song |
| Discord status, Last.fm scrobbling, self-update | A plugin catalogue, signed plugins |
| Writing richer info next to a song or into its tags | |
| Plugins for lyrics, covers, metadata, playback and sound effects | |
