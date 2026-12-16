# Metadata Design Decisions

Why [[Metadata Standard]] looks the way it does, in plain words. For the ideas first, read [[Metadata Format in Plain Words]].

Each entry says where it stands:

- **Built**: decided, and it is in Shirabe today.
- **Decided**: settled, not built yet.
- **Proposed**: the draft's recommendation. Still open to change.

## The shape of the format

### "Dynamic" means a timeline (Decided)
The word was first misread as "custom fields". It means **what is shown changes along the song**: a second singer appears, the
cover changes, a credit is highlighted. Custom fields are part of the format too, but they are the *extensible* part, not the
dynamic one. Custom fields were built first; the timeline waits for a player that can show it.

### Plain JSON (Proposed)
The goal is a format other programs can implement alone, so: plain JSON, no schema language, no linked-data machinery.
Any language can read it in minutes. *The cost:* no automatic fit with linked-data tools; a mapping can be added later
without changing the format. *Rejected:* JSON-LD/RDF (a lot of machinery for a first version), flat key-value tags like
Vorbis comments (no structure for credits and links), XML (heavier, no benefit).

### One source and one layer per document (Proposed)
A document says where it came from once, not once per field. Per-field attribution would triple every document and nothing
needs it yet. *Revisit* when community corrections need to credit individual changes.

### Names: no prefix, `local:`, `shirabe:`, or a domain you own (Decided)
Nothing has to be registered, which fits "anyone can implement it". Owning a domain is a cheap proof of owning a name.
*Weakness:* a domain can expire and change hands. Accepted: the worst case is a field with an unexpected meaning.
*Rejected:* a central registry (needs an authority), an `x-` free-for-all (collisions), UUIDs (unreadable).

### Field types travel with the document (Built)
Five types: `text`, `number`, `boolean`, `date`, `link`, each one value or several. An editor needs to know whether to show a
text box or a date field, and another program needs the same to show an unknown field sensibly. *Maybe later:* `choice`, `rating`.

### Identity: a UUID plus outside identifiers (Decided)
Titles change and files move, so a song is identified by a stable id (a version 7 UUID in the library), never by a name or
path. Documents may also carry ISRC or MusicBrainz ids, so the same recording can be recognised between libraries. *Open:*
how to decide that two songs are the same when ids are missing or disagree. That is for when Shirabe has a server.

## Pictures

### Covers are links, fetched by default (Built)
A cover in a document is a `url`, with an optional fingerprint (`sha256`) and optional `rights`. Embedded covers inside audio
files work exactly as before; a link is one more place a cover can come from.

*Why links:* documents stay small, the picture stays with whoever owns it, and one picture can serve many documents.
*Rejected:* pictures inside the document (huge, and every copy would redistribute the picture).

| Risk | What protects you |
|---|---|
| Links die | Shirabe keeps the last good copy and shows the normal placeholder. The document still works. |
| The picture behind a link changes | With a `sha256`, a download that does not match is thrown away. |
| Fetching tells the website who looks at what | There is a switch, and Shirabe only fetches when the picture is about to be shown. |
| A bad document points somewhere nasty | `https` only, at most three redirects, a size limit, and it must really be an image. |
| A link looks like permission | `rights` is separate and defaults to "unknown". A link never allows republishing. |

### Videos are a list of links (Decided)
`video` works like `artwork`: several links, each with a label, and a player takes the first one it can play. A list lets
one document offer a second format without a new field. The video is downloaded before it plays, and its sound is ignored,
so what you hear stays your own file.
*Rejected:* a single link (no way to offer a fallback). *Not yet:* an offset for a video that does not start with the song.

### Rights per kind of content (Decided)
Audio, lyrics, artwork and extras have separate rights. For artwork that is `rights` on a link. Audio and lyrics get theirs
in their own versions.

## Layers and how a value is chosen

### Three layers, field by field (Built for canonical and community)
`canonical`, `community`, `personal`. Your own data is never overwritten by the other two. A field's value is the first
one found in this order: **personal → canonical → community → the file's own tags.** It is decided field by field, so the
tags fill exactly the gaps no document fills.

*Known limit:* an empty value counts as "no value", so the format cannot say "this field is deliberately blank". If that
matters, a later version can add a "cleared" marker.
*Today:* the songs list uses canonical and community documents (title, artists, album, cover link). Personal documents do not
change it yet.

### Lists are replaced whole, never merged (Proposed)
If a layer has `credits`, those credits are shown, not a blend of two layers' lists. Merging item by item produces results nobody
wrote (duplicates, half-fixed credits) and needs matching rules. The same goes for a timeline.

### Unknown things are kept (Proposed)
A program that edits a document keeps every field, prefix and track it does not understand, writes them back unchanged, and
never removes a field as a side effect. That is the project's "never silently discard user data" turned into a rule other
programs can follow.

### Version of the format and revision of the document (Proposed scheme)
`version` is the format's; `revision` counts changes to one document. While the major version is 0 nothing is promised.

## Where documents are kept

### Rows per field in the library (Built)
Your own fields are stored one row per field (song, layer, name, JSON value) plus a table of definitions. That allows
queries such as "all songs with mood = driving" and small edits. *Rejected:* one JSON blob per song (can't be queried without
reading all of them) and a column per field (needs a database change for every new field).
Editing the title or artist of a song does not rewrite the file's tags; those edits would stay in the library.

### A sidecar file and a tag inside the file (Built)
Both are supported. A **sidecar** is easy to edit and never touches the audio. A **tag** travels with the file, which is
what an artist publishing release files wants.

- The file decides which song a document belongs to.
- If both exist for the same layer, the higher `revision` wins; on a tie, the sidecar (a person can edit it).
- A **personal** document is never written next to a song or into it unless you ask: folders get shared.

### What a scan does with them (Built)
A scan reads the sidecar and the tag of every file and stores each document exactly as written. A changed sidecar is noticed
even if the audio did not change. A document that breaks the rules is kept and marked. One that cannot be read never stops the
song from being scanned.

*One thing a scan never does:* merge a **personal** document found with a file into your own fields. The file may be someone
else's notes, and merging on every scan would bring back fields you removed. Shirabe shows it, and you decide.

### Applying a document is explicit and previewed (Built)
Studio can apply a document to a song; Properties can copy a personal document that came with a song. Always a preview in plain
sentences first. Personal documents copy their custom fields (skipping clashes and unchanged values); canonical and community
documents are kept whole as another layer. A document with errors is refused.

### Writing into an audio file is explicit, confirmed and checked (Built)
The only thing Shirabe ever writes into audio files, and never as a side effect: you choose it and are told the file changes.
It copies first, reads back, and restores the copy if anything but the new tag differs. *Limit:* the check covers the main
tags and the cover, not every frame; formats Shirabe cannot write are refused with the file untouched.

## The timeline (specified, not built)

### State, not events (Proposed)
A timeline is tracks of keyframes that mean "**from this time on**, the value is X". What is shown at any moment is worked
out from the document and the time alone.

*Why:* the project requires that seeking restores the right state and that nothing replays or piles up. With an event
stream ("show the guest at 1:32") a client that seeks must remember to replay what it skipped, and undo it when seeking back,
a classic bug source. With state there is nothing to remember.
*Rejected:* an event stream, cues with a start and an end (overlaps need rules), and existing formats (WebVTT, SMIL, LRC: none
has typed tracks for credits and artwork).
*Cost:* "show this for ten seconds" takes two keyframes, not one cue with a length.

(The **lyrics** engine uses the same idea on purpose: which line is current is a pure function of the position. That is why
seeking and repeating just work there. See [[Dev Lyrics Engine]].)

### Media time, and a length check (Proposed)
Keyframe times are positions in the recording, unaffected by speed, pitch or crossfade. A timeline records the length of the
audio it was made for; if the audio is more than a second different, Shirabe should not apply it automatically, because
another master or edit would make every keyframe wrong. *Open:* an `offset` to adapt a timeline to a slightly different
encode, rather than refusing it.

### Which tracks (Proposed)
`title`, `artwork`, `performers`, `highlight`, `description`, `note`, plus namespaced ones of your own. Performers and
highlights hold whole credits, matched to the document's own credits by role and id (or name), not by position, so editing
the credits does not silently re-point a timeline.

### Never hide, never force (Decided)
A timeline changes what is *emphasised*, never what is *reachable*: full credits and descriptions stay available. A recording
without a timeline works normally. Transitions are hints, and are plain cuts when you asked for reduced motion.

## Left out on purpose

Ratings, notes and tags (the next personal-data feature), release and artist subjects, annotations, lyrics inside documents,
and signatures. Their names are reserved so nobody takes them in the meantime.

## Still open

1. Is "state at a time" the right timeline model, even though "show this for ten seconds" needs two keyframes?
2. Should a timeline for audio more than a second off be refused, or applied with a warning?
3. Is the list of tracks enough for a first version?
4. How should lyrics live in documents (text, timing, translations, licences)? Today lyrics are separate files and tags.
5. Editing the core fields (title, artist, album) in Properties, and letting your personal documents change the songs list.
