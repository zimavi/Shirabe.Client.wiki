# Plugins

Plugins are add-ons that other people write. They can find lyrics and covers for your songs, offer song information to look
through, show what is playing somewhere else, or control the player. Shirabe works fully without them, and none are installed
by default.

> [!WARNING]
> **Plugins are not sandboxed.** A plugin runs inside Shirabe with the same access to your files and account as Shirabe
> itself. The permissions described below control what Shirabe *lets* a plugin do. They cannot stop a plugin that wants to get
> around them. Install only plugins from people you trust.

Everything is on one page: **Settings → Plugins**.

## Installing a plugin

A plugin is a single `.shplugin` file.

1. **Settings → Plugins → Install plugin...** and pick the file.
2. Shirabe shows the plugin's name, version, author, the permissions it asks for, and the file's **SHA-256 checksum**. If the
   author published a checksum, compare it. Plugins are **not signed**, so Shirabe cannot tell who made one.
3. Press **Install**. The plugin is added but stays **off**.

Installing a file of a plugin you already have is an update: the old version keeps running until you press **Reload**, and your
earlier answers are kept.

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
| Connect to *a server* | Send requests to that one server, through Shirabe |

A plugin that was updated and now asks for something new loads with the answers it has, and the page marks it with **New
permissions to review**. The new permission counts as *no* until you answer.

The network permission covers what the plugin sends *through Shirabe*. Plugins can reach the network in other ways, and
Shirabe cannot stop that. Only `https` servers are used. The one exception: if a plugin has a setting where you type your own
server's address, you may use `http` for that server after a warning.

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
- **Playback and queue.** These plugins work in the background, for example by writing the playing song to a file for a
  stream overlay. They do only what you allowed.

## The order of plugins

With the arrows (**Move up** and **Move down**) you choose whom Shirabe asks first. It only matters when more than one plugin
can answer the same question. Metadata is the exception: it asks all of them.

## Off, Reload and Remove

- **Off** unloads the plugin. **Reload** unloads it and loads it again, for example to use an update. Shirabe tries to free the
  plugin from memory completely. If a plugin keeps something running that it should have stopped, the page says **Restart
  Shirabe to finish**, and that plugin cannot be switched on again until you do.
- **Remove** deletes the plugin from Shirabe. You are asked whether to also delete what it saved (its files and secrets, and the
  covers it found). A developer folder is never deleted.
- Each plugin card has an **Activity** list: what the plugin wrote to its log, and why Shirabe refused one of its answers.
  Look here first when something does not work.

## When a plugin misbehaves

- Every call to a plugin gets about ten seconds. A plugin that fails or takes too long simply has "nothing to offer".
- A plugin that stopped Shirabe from starting is **switched off at the next start**.
- Start Shirabe with `--no-plugins` for **safe mode**: nothing is loaded and nothing can be switched on until the next normal
  start. Use it if a plugin keeps causing trouble.

## Where plugins are kept

Inside Shirabe's data folder (see [[Your Library and Your Data]]):

| What | Where |
|---|---|
| Installed plugins | `plugins\<id>\` |
| What a plugin keeps for itself | `plugin-data\<id>\` |
| Your answers, order and plugin settings | `plugins.json` |
| Plugin secrets | your system's secure storage, not a file. On macOS they are kept only until Shirabe closes, and the page says so |

## Limits

- Plugins are new. The way they talk to Shirabe may still change, and a plugin built for another version may be refused.
- There is no plugin catalogue and no install from a link: you get the file from the author.
- A wrong cover from a plugin stays until you remove that plugin together with its data.
