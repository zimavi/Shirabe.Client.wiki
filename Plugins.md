# Plugins

Plugins are add-ons that other people write. They can find lyrics and covers for your songs, offer song information to look
through, show what is playing somewhere else, or control the player. Shirabe works fully without them, and none are installed
by default.

> [!WARNING]
> **No sandbox is perfect, and not every plugin has to run in one.** The permissions and the sandbox described below limit what a
> plugin can do. Still, install only plugins from people you trust.

Everything is on one page: **Settings → Plugins**.

## Installing a plugin

A plugin is a single `.shplugin` file.

1. **Settings → Plugins → Install plugin...** and pick the file.
2. Shirabe shows the plugin's name, version, author, the permissions it asks for, and the file's **SHA-256 checksum**. If the
   author published a checksum, compare it. Plugins are **not signed**, so Shirabe cannot tell who made one.
3. Press **Install**. The plugin is added but stays **off**.

Installing a file of a plugin you already have is an update: the old version keeps running until you press **Reload**, and your
answers to the permissions are kept. If you had allowed it to run without a sandbox or with full access (below), Shirabe asks
about that again.

(Writing a plugin yourself? **Add developer folder...** loads it straight from its build folder. See [[Dev Writing Plugins]].)

## Switching it on

Use the plugin's switch. The first time, Shirabe asks what the plugin may do. **Every permission starts off**, and you decide on
each one. You can change any answer later, and it takes effect at once, even while the plugin runs.

| Permission | What it lets the plugin do |
|---|---|
| Provide lyrics | Supply lyrics for songs that have none of their own |
| Provide covers | Supply cover pictures, for songs without one and for the Discord card |
| Provide metadata | Offer song information that you can look through and apply |
| See what is playing | Read the current song and playback state, and be told when they change |
| Control playback | Play, pause, skip, seek and change the volume |
| See the play queue | Read the queued songs |
| Change the play queue | Jump to, remove and reorder queued songs, and clear what is upcoming |
| Keep secrets | Store passwords and keys in your system's secure storage |
| Show notifications | Show messages inside Shirabe |
| Change the sound | Process everything that plays, as it plays, to add a sound effect such as a filter. Only a plugin with full access can ask for it |
| Connect to *a server* | Send requests to that one server, through Shirabe |

A plugin that was updated and now asks for something new loads with the answers it has, and the page marks it with **New
permissions to review**. The new permission counts as *no* until you answer.

In a sandbox, Shirabe is a plugin's only way to the network, so it reaches the servers you allow and no others. A cover a
plugin points to is also fetched only from a server you allow it. Only `https` servers are used. The one exception: if a plugin
has a setting where you type your own server's address, you may use `http` for that server after a warning.

## How plugins are kept apart

Each plugin runs in a program of its own, inside a **sandbox** made by your system: your files and the network are closed to it,
apart from a folder of its own and what you allow. The plugin's card says how it runs.

| Your system | The sandbox | What to know |
|---|---|---|
| Windows | An AppContainer | Nothing to install. The sandbox needs to read Shirabe's program folder, so Shirabe lets Windows' *ALL APPLICATION PACKAGES* read it. A plugin cannot start other programs and may use at most 512 MiB of memory. |
| Linux | [bubblewrap](https://github.com/containers/bubblewrap) | The package `bubblewrap` must be installed. The `.deb` and `.rpm` packages require it; otherwise install it yourself. Ubuntu 24.04 and later may not let it work without an AppArmor profile. |
| Linux, Flatpak | Flatpak's own sandbox | Nothing to install. A plugin that refuses to stop may keep running, still in its sandbox, after you switch it off or close Shirabe. |
| macOS | `sandbox-exec`, part of macOS | Nothing to install. A plugin can tell whether a file exists and how large it is, but not read it. A plugin that refuses to stop may keep running, still in its sandbox, after you close Shirabe. Apple calls this tool deprecated. |

A sandbox does not stop everything: a plugin can still keep your processor busy, use memory (outside Windows), fill its own folder,
and send what it knows to a server you allowed. A flaw in your system's sandbox would also get past it.

### When there is no sandbox

A plugin that cannot be put in a sandbox **does not start**, and its card says why. If you trust it, **Run without a sandbox...**
lets it, after a warning. It still runs apart from Shirabe, but nothing then holds it to its limits on your files and the
network. Where a sandbox works, it is used anyway. **Require a sandbox again** takes your permission back.

### Plugins that ask for full access

Some plugins cannot work in a sandbox and ask to run **inside Shirabe**. Such a plugin can read and change your files, use the
network and read the sign-ins Shirabe saved, **whatever the permissions say**, and it can crash Shirabe. Shirabe says so before
you install it, and it **does not start** until you press **Allow full access...** on its card and confirm. **Withdraw full
access** stops it again; Shirabe may need a restart to be rid of it.

Both of these permissions belong to the files you installed: **installing another file of the plugin asks again.** A developer
folder keeps your answer.

## What plugins are told

A plugin that finds lyrics, covers or metadata is told the song's **title, artists, album and length**. It is never told where
the file is, or given the file. Whatever the plugin then does with that (for example, ask a website) is the plugin's business,
which is why the network permission names the server.

## How each kind shows up

- **Lyrics.** Shirabe uses lyrics from your own files first. Only when a song has none, and only while the lyrics panel is open,
  it asks your lyrics plugins in the order you set, and the first answer wins. The panel says which plugin the lyrics came from.
  Lyrics from plugins are shown, not saved: nothing is written to your library or your files.
- **Covers.** For a song with no cover, your cover plugins are asked (if *Settings → Connections → Download linked artwork* is
  on), and the Discord card asks them too (if *Look up album covers online* is on, and the Discord status is on). A cover a plugin
  found is remembered for that song and stays even if you switch the plugin off. Removing the plugin *with what it saved*
  forgets those covers.
- **Metadata.** Open a song's **Properties** and press **Find metadata...**. Every plugin that may be asked answers, and all
  results are listed, each saying which plugin it is from. **Preview...** shows what would change, and nothing changes until
  you press Apply. Results are always *community* information: they never overwrite your own fields. An applied document can
  be replaced by another one, but not yet removed.
- **Sound effects.** A plugin can add an effect to the sound. Since it works on the audio itself, inside Shirabe, it needs **full
  access** (above) and the **Change the sound** permission. Its effects run after Shirabe's own, in the order of your plugins. A
  faulty effect can make the sound stutter or crash Shirabe. If one stops working, Shirabe switches it off and the plugin's
  card says why, until the plugin is reloaded. Switching the plugin off, or the permission, takes the effect out at once.
- **Playback and queue.** These plugins work in the background, for example by writing the playing song to a file for a
  stream overlay. They do only what you allowed.

## The order of plugins

With the arrows (**Move up** and **Move down**) you choose whom Shirabe asks first. It only matters when more than one plugin
can answer the same question. Metadata is the exception: it asks all of them. For sound effects it is the order they are applied
in, within the same kind of effect.

## Off, Reload and Remove

- **Off** stops the plugin. **Reload** stops it and starts it again, for example to use an update. For a plugin with full access,
  Shirabe has to free it from memory; if the plugin keeps something running that it should have stopped, the page says
  **Restart Shirabe to finish**, and that plugin cannot be switched on again until you do. (For Flatpak, see the table above.)
- **Remove** deletes the plugin from Shirabe. You are asked whether to also delete what it saved (its files and secrets, and the
  covers it found). A developer folder is never deleted.
- Each plugin card has an **Activity** list: what the plugin wrote to its log, and why Shirabe refused one of its answers.
  Look here first when something does not work.

## When a plugin misbehaves

- Every call to a plugin gets about ten seconds. A plugin that fails or takes too long simply has "nothing to offer".
- A plugin that crashes does not take Shirabe with it (unless it has full access). Its card says what happened; press
  **Reload** to start it again.
- If Shirabe closes while a plugin is starting, that plugin is **switched off at the next start**.
- Start Shirabe with `--no-plugins` for **safe mode**: nothing is loaded and nothing can be switched on until the next normal
  start. Use it if a plugin keeps causing trouble.

## Where plugins are kept

Inside Shirabe's data folder (see [[Your Library and Your Data]]):

| What | Where |
|---|---|
| Installed plugins | `plugins\<id>\` |
| What a plugin keeps for itself | `plugin-data\<id>\` |
| Your answers, order and plugin settings | `plugins.json` |
| Plugin secrets | your system's secure storage, not a file. On macOS that is the login keychain, which asks again after an update ([[Troubleshooting]]) |

## Limits

- Plugins are new. The way they talk to Shirabe may still change, and a plugin built for another version may be refused.
- There is no plugin catalogue and no install from a link: you get the file from the author.
- A wrong cover from a plugin stays until you remove that plugin together with its data.
