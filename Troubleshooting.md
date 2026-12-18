# Troubleshooting

## macOS will not open the app

Shirabe is not signed by a registered developer. Try to open it once, then go to **System Settings → Privacy & Security**
and press **Open Anyway**. Shirabe needs macOS 15 or later.

If macOS says the app is **damaged** (releases up to 0.2.0-beta.2 may), and you downloaded it from the
[releases page](https://github.com/zimavi/Shirabe.Client/releases), run this in Terminal:

```
xattr -dr com.apple.quarantine /Applications/Shirabe.app
```

## macOS asks for my password after an update

Shirabe keeps your Last.fm sign-in, and anything a plugin saved as a secret, in the login keychain. It is not signed by a
registered developer, so to macOS every version is a different app, which has to be allowed again. Enter your password and
choose **Always Allow**; expect the question again after the next update. If you refuse, Shirabe cannot read what it saved.

## Lyrics are out of sync on macOS

Seen on versions up to 0.5.0, with *Playback speed control* on and *Keep pitch* off. The cause was not found. Update
Shirabe, or turn **Keep pitch** on, or turn speed control off (*Settings → Audio*).

## The window disappeared, or there is no tray icon (Linux)

Many Linux desktops have no system tray (GNOME needs the AppIndicator extension, and some shells do not show it). Turn
*Settings → General → Keep running in the tray* off, which is the default on Linux, so closing the window quits.

## Windows: upgrading from 0.1.0 to 0.2.0-beta.2

Those versions keep your library in the folder the app is installed in (`%LOCALAPPDATA%\Shirabe`), so **installing a newer
version over them, or uninstalling them, can delete the library and settings**. Quit Shirabe (from its tray icon) and copy
that folder somewhere else first. After installing the new version, quit it too, delete any `library.db*` files in
`%LOCALAPPDATA%\ShirabeData`, then copy `library.db*`, `settings.json`, `session.json`, `artwork` and `themes` from your
copy into that folder.

## Last.fm asks me to sign in every time

Shirabe keeps the sign-in only in the system's secure storage. On Linux that needs `libsecret` and an unlocked keyring (such
as GNOME Keyring). On macOS it is the login keychain, which asks again after an update (see above).

## "Could not start the audio engine"

Shirabe could not load its audio libraries or could not open any sound output; the message ends with the reason. Check
that a speaker or headphones are connected and enabled, then restart Shirabe. If it keeps happening with a release
download, please report it with the whole message.

## My folder shows no songs

- Only these types are scanned: mp3, flac, ogg, oga, opus, wav, m4a, aac, wma, aiff, aif.
- A file can be listed and still not play if it holds an unusual codec for its type. The message in the player bar says why.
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

## There is no Video switch, or no picture

- The switch is in **immersive mode** (press **F**), and only for a song that has a video.
- A file beside the song needs **exactly the song's name**. On Linux its ending must be in lower case.
- *Settings → Codecs* lists the formats that play on this computer. H.264 and H.265 (HEVC), which most `.mp4` files are,
  need decoders from outside Shirabe: on Windows and macOS the system's (on Windows, H.265 needs Microsoft's "HEVC Video
  Extensions", and 10-bit H.264 does not play with them), on Linux the FFmpeg libraries your distribution installs (6.1
  or newer; some builds, such as Fedora's `ffmpeg-free`, leave H.264 or H.265 out). On Linux and Windows the page can
  also use the folder of your own FFmpeg; it says why a folder does not work. Choosing a different folder after one was
  used needs a restart of Shirabe.
- The song's details (the *i* button) say when a video was found but cannot be played, or could not be downloaded. Play
  the song again to retry a download.
- A linked video needs *Settings → Connections → Download linked videos*.
- If the picture is broken or black, turn off *Settings → Codecs → Decode video on the graphics card*.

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

## A plugin does not work

- Is it **switched on**, and did you allow what it needs? Everything starts off. See [[Plugins]].
- Open its card in *Settings → Plugins* and read **Activity**: it says why the plugin failed or why Shirabe refused an answer.
- The card says **the sandbox could not be set up**, that bubblewrap is missing, or that there is no sandbox: on Linux
  install `bubblewrap` (Ubuntu 24.04 and later may also need an AppArmor profile for it). If Shirabe lies directly in a shared
  folder such as your home or Downloads folder, move it into a folder of its own. [[Plugins]] explains the rest, including **Run without a sandbox...**.
- *Could not start* or *Restart Shirabe to finish*: press **Reload**, or restart Shirabe. A plugin that stopped Shirabe from
  starting is switched off at the next start.
- If Shirabe misbehaves because of a plugin, start it with `--no-plugins` (safe mode), then remove the plugin.

## Settings look reset

An unreadable `settings.json` is replaced by the defaults the next time you change something. Your library is separate and
is not affected.

## I need more information

Report problems on [GitHub](https://github.com/zimavi/Shirabe.Client/issues); *Settings → About* has the version to
mention. To see errors yourself, run Shirabe from your IDE or with `dotnet run` in a **Debug** build. Every exception, and everything the tag reader complains
about, is written to the console there. See [[Dev Getting Started]].
