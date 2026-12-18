# Song Details and Studio

Two places let you look at, and add to, what Shirabe knows about a song: the **Properties** panel for one song, and **Studio**
for writing richer information files. Both are optional. You can use Shirabe for years without opening either.

## Properties

Right-click a song and choose **Properties**. A panel opens over the list with:

- **Custom fields**: your own information about the song. Add a field (a name and a type: text, number, yes/no, date or link;
  one value or several), fill it in, change it, remove it. A mood, "where I found it", a link to a story. Fields you make
  here are only yours, and a rescan never touches them. Press **Save** to keep the changes, **Cancel** to drop them.
- **Documents with this song**: information files that came with the song (see below), who made them, and what they say.
- **File tags**: everything the audio file's tags contain, read-only, including tags Shirabe does not otherwise use.
- **Audio**: the technical facts (length, format and so on).
- **Export...** and **Save next to the audio**: write your own fields out as a file (see "Files" below).

## What is a "document"?

Shirabe keeps richer information about a song in small JSON files called **documents**
(see [[Metadata Format in Plain Words]]). A document says who made it and in which **layer**:

| Layer | Plain meaning | Who writes it |
|---|---|---|
| **personal** | Your own notes and fields. Private. | You |
| **canonical** (shown as "artist") | The facts: the real title, who played what, the cover. | The artist or publisher |
| **community** | Corrections and extra context from other people. | Anyone |

What shows in your songs list is decided field by field, in this order: your own, then canonical, then community, and the
file's own tags fill whatever is still empty. So if an artist's document gives a title, that title is shown instead of
the tag's; if it gives no album, the album from the tag stays. Your **personal** documents never change the list on their
own; you decide what to copy.

## Files

A document can live in three places:

1. **In Shirabe's library only** (what the Properties panel does for your own fields).
2. **Next to the song** as a *sidecar*: `Some Song.flac` gets `Some Song.flac.shirabe.json`. Easy to edit, easy to share,
   and the audio file is untouched.
3. **Inside the song** as a tag called `SHIRABE_METADATA`. Travels with the file wherever it goes. This changes the audio file.

When you rescan or open Properties, Shirabe reads sidecars and these tags and shows what it finds. Documents that break
the format's rules are kept and marked, not thrown away.

## Studio

Click **Studio** in the sidebar. It is a workshop for documents: you fill in fields, and Studio writes the file.

> The form described here comes with the release after 0.7.0-beta.1. Older versions edit the JSON text directly.

### Starting

The **File** button at the top has two entries:

- **New document...** starts one for a song you choose. Pick the layer: personal (empty), or artist/community (filled in from
  the song's tags: title, artist, album).
- **Open a document...** loads a `.shirabe.json` file and **checks it** against the format. A file with one document opens
  straight in the editor. A file with several shows them as a list, each with its problems and an **Edit...** button.

### The form

| Card | What you fill in |
|---|---|
| **Basics** | Title and description. |
| **Credits** | Who did what: a role, the artist's name, a note, an identifier. |
| **Releases** | Albums or singles: title, date, disc, track. |
| **Artwork**, **Video**, **Links** | Web addresses (`https://`), with a label. **More** unfolds media type, size, hash and licence. |
| **Custom fields** | Your own fields: a name, a type, one value or several. |
| **Document** | The layer, who wrote it, and other identifiers of the recording (ISRC, MusicBrainz). |

- **Add** makes a new entry. The cross removes one. The **...** button, or a right click beside the boxes, moves it up or
  down, duplicates or removes it.
- Roles, identifier schemes and licences are drop-down lists. You can also type your own; a role of your own needs a
  namespace, such as `example.com:theremin`.
- A problem shows under the entry it is about. The line at the top turns green when the whole document is valid.
- What the form has no box for, such as a presentation timeline, is kept as it is.

### Advanced

**Advanced** shows the same document as JSON text, checked as you type, with the line and column for broken JSON. **Form**
takes you back once the text can be read.

### Saving

The **Save** button stays at the bottom of the window. A document can only be saved when it is valid.

| Menu entry | What it does |
|---|---|
| **Save** | Writes back to the file you opened. Only there for a file with one document, and it refuses if the file changed in the meantime. |
| **Save as file...** | Saves it anywhere. |
| **Save as sidecar** | Writes `<song>.shirabe.json` next to the audio, keeping any other layers already in that file. |
| **Write into the audio file...** | Puts it into the song's `SHIRABE_METADATA` tag. Asks first. |
| **Apply to the library...** | Shows a preview in plain sentences, then adds it to the song in your library. |

The last three need a song: use **Choose song...** at the top of the editor.

Studio will not open another document over one with unsaved changes. **Close editor** throws them away without asking.

### Is writing into the audio file safe?

It is the one time Shirabe changes an audio file, so it is careful:

- it always asks, and says that the file itself changes and that anyone you share it with receives the document;
- it copies the file first, writes, reads it back, and **puts the original back** if the tag is not what was written or if
  the title, artist, album, track numbers, length or cover changed;
- if the song is playing, Shirabe lets go of the file for a moment and then loads it again at the same place;
- if another program has the file open, it says so and changes nothing.

Not every format has been tried. MP3 and FLAC are tested; for others Shirabe stops and leaves the file as it was if it
cannot write.

### Personal documents and sharing

Folders get shared. A personal document next to a song, or inside it, would carry your private notes along. Shirabe never
does that by itself, only when you explicitly choose to.
