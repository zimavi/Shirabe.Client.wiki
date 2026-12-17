# Shirabe Metadata Format, draft 0.2

> **Status: draft.** Anything may change until 1.0. Want the friendly version first? Read [[Metadata Format in Plain Words]].
> The reasons behind each rule, and the questions still open, are on [[Metadata Design Decisions]].
>
> **What is implemented.** [Shirabe.Metadata](https://github.com/zimavi/Shirabe.Metadata) is a reference implementation in C#
> (reading, checking and writing documents); Shirabe's Studio, song properties and library use it. Sections 1 to 7 and 9 to 13 are in
> use, except that personal documents do not yet change what the songs list shows (section 10.3 is applied to the canonical
> and community layers and the file's tags). **Section 8, the presentation timeline, is specified but no player shows it yet.**
> New in 0.2: the `video` field (section 7.4). Shirabe.Metadata reads and checks it, and Shirabe's immersive mode plays
> linked videos (versions after 0.6.1).

Shirabe treats music as more than audio files and tags. Credits, artwork, context and personal notes are structured
data that belong to a music *entity*, not to a file. And a recording does not have to look the same from its first
second to its last: a second vocalist joins, the cover changes, a medley moves on to its next part. This page defines
an open format for all of that, so that other applications can read, write, import and export it without any Shirabe
software.

The key words MUST, SHOULD and MAY are used as in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## 1. Goals and non-goals

**Goals**

- Describe a recording (later also releases and artists) with stable identity, structured credits and linked artwork.
- Describe how what is shown about a recording changes along its timeline, in a way that stays correct when the
  listener seeks, loops or changes the playback speed.
- Let anyone add their own fields without asking permission and without breaking other applications.
- Keep canonical, community and personal information apart, and never let one overwrite another.
- Say where each piece of information came from.
- Be small enough to implement in an afternoon in any language: plain JSON, no schema language required.

**Non-goals for 0.2**

- Audio, image or video *content*. The format only points at it.
- Lyrics and annotations. They are planned as extensions (section 14).
- Tools for authoring presentations. The format has to be writable by hand and by any tool.
- How documents are synchronised or federated between servers.
- Mapping from ID3 / Vorbis tags. That is an importer concern and gets its own page.

## 2. Concepts

| Term | Meaning |
|---|---|
| **Subject** | The entity a document is about: a `recording` in 0.2. `release` and `artist` use the same envelope and get their fields in a later version. |
| **Document** | A JSON object that makes statements about one subject, from one source, in one layer. |
| **Layer** | `canonical`, `community` or `personal`: whose statements these are (section 10). |
| **Field** | A named statement inside a document: `title`, `credits`, `presentation`, `local:mood`. |
| **Namespace** | The part of a field name before the colon. It says who defines the field (section 9). |
| **Timeline** | The `presentation` field: tracks of keyframes that change what is shown while the recording plays (section 8). |

A subject normally has several documents: one from the file's own tags (read by the application, not stored in this
format), perhaps one from the artist, any number from the community, and the user's own personal one.

## 3. Document

A document is a UTF-8 JSON object, usually saved with the extension `.shirabe.json`.

```json
{
  "format": "shirabe.metadata",
  "version": "0.2",
  "subject": {
    "type": "recording",
    "id": "0192f0a8-7c1e-7a53-9d0e-3b6f2a1c4d55",
    "identifiers": [ { "scheme": "isrc", "value": "QZ0000000001" } ]
  },
  "layer": "personal",
  "source": { "kind": "user", "created": "2026-11-22T18:04:00Z", "updated": "2026-11-22T18:30:12Z" },
  "revision": 3,
  "definitions": { },
  "fields": { }
}
```

| Member | Required | Meaning |
|---|---|---|
| `format` | yes | Always `"shirabe.metadata"`. Lets a reader recognise the file. |
| `version` | yes | Format version as `"MAJOR.MINOR"` (section 12). |
| `subject.type` | yes | `"recording"` in 0.2. |
| `subject.id` | yes | Stable identifier of the subject: a UUID (any version; Shirabe mints version 7). Never a title or a path. |
| `subject.identifiers` | no | External identifiers, used to match the same subject across libraries, where `id` differs. Each is `{ "scheme", "value" }`. |
| `layer` | yes | `"canonical"`, `"community"` or `"personal"`. |
| `source` | yes | Provenance of the whole document (section 10.2). |
| `revision` | yes | Integer, 1 for the first version of the document, +1 for each change by its author. |
| `definitions` | no | Type information for extension fields used below (section 9.3). |
| `fields` | yes | The statements: an object from field name to value. May be empty. |

**Identifier schemes** are lowercase names. `isrc`, `musicbrainz.recording`, `musicbrainz.release` and
`musicbrainz.artist` are defined here. Any other scheme MUST be namespaced like a field (`example.com:catalogue-no`).

## 4. Values

Field values are plain JSON. Each field has one of these types, fixed by its definition (core fields, section 5) or
declared in `definitions` (extension fields, section 9.3).

| Type | JSON | Notes |
|---|---|---|
| `text` | string | Unicode. |
| `number` | number | |
| `boolean` | `true` / `false` | |
| `date` | string | ISO 8601, partial allowed: `"1998"`, `"1998-07"`, `"1998-07-14"`, or a full UTC timestamp. |
| `link` | object | A reference to something elsewhere, section 7. |
| `credit` | object | Section 6. |
| `object` | object | A structure defined by the core field that uses it (`releases`). |
| `timeline` | object | Section 8. Core `presentation` only. |

A field marked **multiple** holds a JSON array of that type; otherwise it holds a single value. A reader MUST accept
`null` as "no value", and a writer SHOULD omit the field instead.

## 5. Core fields of a recording

Field names without a colon belong to this specification. Applications MUST NOT invent un-namespaced fields.

| Field | Type | Multiple | Meaning |
|---|---|---|---|
| `title` | text | no | The recording's title. |
| `credits` | credit | yes | Who did what, section 6. |
| `releases` | object | yes | Where the recording was published: `{ "title", "date"?, "disc"?, "track"?, "id"? }`. `id` is the release's own identifier when known. |
| `artwork` | link | yes | Pictures: covers, booklet pages, photographs. Section 7. |
| `video` | link | yes | Videos that show the recording, such as a music video, best first. Section 7.4. |
| `links` | link | yes | Other pages about the recording (an artist's notes, an article). Section 7. |
| `description` | text | no | Context in the artist's or contributor's own words. |
| `presentation` | timeline | no | What changes on screen while the recording plays. Section 8. Optional: a recording without one is shown normally. |

Technical facts that belong to a file (duration, bit rate, size) are not metadata in this sense and are not part of
the format.

## 6. Credits

Credits are structured data, never one free-text field.

```json
{ "role": "guitar", "artist": { "name": "Example Guitarist", "id": "0192f0a9-1111-7000-8000-000000000001" } }
```

| Member | Required | Meaning |
|---|---|---|
| `role` | yes | What the person did (below). |
| `artist.name` | yes | Display name at the time of writing. Names change, so also give an id when you can. |
| `artist.id` | no | Stable identifier of the artist. |
| `artist.identifiers` | no | As for subjects. |
| `note` | no | Short free text, for example "uncredited" or "backing vocals on the bridge". |

**Core roles:** `artist` (main artist), `featured`, `album-artist`, `vocals`, `guitar`, `bass`, `drums`, `keyboards`,
`composer`, `lyricist`, `arranger`, `producer`, `recording-engineer`, `mixing-engineer`, `mastering-engineer`.
Other roles MUST be namespaced (`example.com:theremin`). Order matters: credits are listed in the order the author
wants them shown.

Two credits are **the same credit** when their `role` is equal and either both have an `artist.id` and those are equal,
or one of them lacks an id and the `artist.name` values are equal. Timelines (section 8) use this to refer to credits.

## 7. Links and artwork

A `link` is how this format refers to anything that is not text, covers included. It is deliberately a reference, not
the content: documents stay small, and the content stays with whoever holds the rights to it.

```json
{
  "url": "https://example.com/art/cover-front.jpg",
  "role": "front",
  "mime": "image/jpeg",
  "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "width": 1200,
  "height": 1200,
  "label": "Front cover",
  "rights": { "license": "CC-BY-4.0", "holder": "Example Artist", "evidence": "https://example.com/art/license" }
}
```

| Member | Required | Meaning |
|---|---|---|
| `url` | yes | Where to fetch it. `https` only (section 7.2). |
| `role` | for `artwork` | `front`, `back`, `booklet`, `disc`, `artist`, `banner`, `other`, or a namespaced value. Not needed for pictures inside a timeline. |
| `mime` | no | Expected media type. |
| `sha256` | no | Lowercase hex SHA-256 of the exact bytes. Strongly recommended for artwork (section 7.1). |
| `width`, `height` | no | Pixels, a hint for choosing between several pictures. |
| `label` | no | Text shown to people. Required in `links` and `video`, since a link on its own says nothing. |
| `rights` | no | Section 7.3. |

### 7.1 Integrity and caching

If `sha256` is present, a client that fetches the link MUST verify the bytes against it and MUST discard the download
on a mismatch. A client MAY then store the picture under its hash and serve it from there without fetching again,
because the hash makes the copy identical to the original by construction. Without a hash the content is mutable: a
client SHOULD keep the last good copy, and MAY refresh it, and falls back to its normal placeholder when the link is
dead. A link failing never breaks the rest of the document.

### 7.2 Safety and privacy (normative for clients)

- Only `https` URLs. A client MUST ignore `http`, `ftp`, `data`, `javascript` and any other scheme, **and `file`** in
  documents of any layer except `personal`; in a personal document, `file:` refers to the user's own machine and is
  allowed. URLs MUST NOT carry credentials.
- Treat the response as untrusted: follow at most 3 redirects, give up on pictures larger than 10 MiB (or the
  client's own lower limit) and on videos larger than a limit the client sets, and only show data that decodes as an
  image or video of a type the client supports.
- Fetching reveals the user's address, and that they looked at this subject, to whoever hosts the link. A client MUST
  let the user turn remote fetching off, and MUST NOT fetch before the picture or video is about to be shown. Shirabe
  fetches linked pictures and videos by default, with a switch in its settings for each.

### 7.3 Rights

Rights over artwork are tracked separately from rights over audio. `rights` is optional and has three optional
members: `license` (an SPDX identifier, `"all-rights-reserved"` or `"unknown"`), `holder` (text) and `evidence` (a
URL showing where the permission comes from). Absent means `"unknown"`.

A link does not grant anyone permission to copy or redistribute what it points to. A client MAY display linked
artwork or video to its own user, and MUST NOT re-upload or republish it on the strength of a link alone.

### 7.4 Video

`video` lists videos that show the recording itself. Order matters: a client takes the first one it can play.

```json
"video": [
  { "url": "https://example.com/video/example-song.webm", "label": "Music video", "mime": "video/webm; codecs=\"vp9\"" }
]
```

- The recording's own audio is what is heard; sound inside the video is not played.
- The video starts together with the recording. 0.2 has no offset between the two.
- `mime` SHOULD be given, with the `codecs` parameter, so that a client can skip what it cannot play without
  downloading it.
- `sha256` and `rights` work as for pictures.
- Which codecs a client plays is its own choice. Shirabe includes decoders for royalty-free codecs only (VP8, VP9, AV1
  and Theora), and plays H.264 and H.265 where the operating system can decode them.

## 8. Presentation timeline

The `presentation` field describes how what a player shows about a recording changes while it plays: the artist
information gains a second vocalist when that vocalist enters, the displayed title moves to the next part of a medley,
the cover changes, a credit is highlighted during a solo.

### 8.1 The model: state, not events

A timeline is a set of **tracks**. Each track controls one aspect of the display, and holds **keyframes**. A keyframe
does not say "do this now". It says **"from this time on, the value is this"**, until the next keyframe of the same
track. There are no events to fire, so none can be missed, doubled or replayed.

**The state at time *t* is a pure function of the document and *t*.** That is what makes seeking, looping and speed
changes correct without special cases (section 8.4).

```json
"presentation": {
  "duration": 236.4,
  "tracks": {
    "performers": [
      { "at": 0,    "value": [ { "role": "vocals", "artist": { "name": "Example Artist" } } ] },
      { "at": 92.5, "value": [ { "role": "vocals", "artist": { "name": "Example Artist" } },
                               { "role": "featured", "artist": { "name": "Example Guest" } } ], "transition": "fade" }
    ],
    "artwork": [
      { "at": 160, "value": { "url": "https://example.com/art/cover-bridge.jpg", "sha256": "2c26b46b68ffc68ff99b453c1d30413413422d706483bfa0f98a5e886266e7ae" } },
      { "at": 200, "value": null }
    ]
  }
}
```

| Member | Required | Meaning |
|---|---|---|
| `duration` | no | Length in seconds of the audio the timeline was written against. Recommended (section 8.5). |
| `tracks` | yes | An object from track name to an array of keyframes. May be empty. |

A **keyframe** is an object:

| Member | Required | Meaning |
|---|---|---|
| `at` | yes | Seconds from the start of the recording, a number ≥ 0. Millisecond precision (three decimals) is enough. |
| `value` | yes | The value of the track from `at` on. `null` returns the track to its **base** (section 8.3). |
| `transition` | no | A hint for how to change to this value: `"cut"`, `"fade"` or `"slide"`. Never required behaviour (section 8.6). |

### 8.2 Tracks

| Track | Value | Effect while active |
|---|---|---|
| `title` | text | The title displayed in place of the recording's `title`: the current part of a medley, a live introduction. It does not rename the recording anywhere else. |
| `artwork` | link | The picture displayed as the cover. The link's `role` is not needed. |
| `performers` | list of credit | The performers to show now (a vocalist joining, a guest leaving). An empty list shows none. |
| `highlight` | credit | One credit to emphasise now: the guitarist during a solo. |
| `description` | text | The description shown in place of the recording's `description`. |
| `note` | text | A short caption from the artist ("recorded in one take"). |

Tracks are independent of one another. Names without a namespace are defined by this specification; other tracks MUST
be namespaced (`example.com:camera`), like fields, and follow the same rules of preservation (section 11).

`performers` and `highlight` use credits (section 6). A client finds the matching entry of the document's own
`credits` by the **same credit** rule and may show its full detail (instrument, note); a credit that has no match is
shown as written.

### 8.3 Evaluating a timeline

For a track and a time *t* (seconds):

1. Take the keyframes of the track, ordered by `at`. If two have the same `at`, the later one in the array wins.
2. Find the last keyframe with `at` ≤ *t*.
3. If there is none, or its `value` is `null`, the track has its **base value**.
4. Otherwise the track has that keyframe's `value`.

The **base value** of a track is what the client would show without a timeline: the field of the same name resolved
as usual (`title`, `description`), the recording's `artwork` (the picture it would normally choose), all of the
credits shown the usual way for `performers`, and nothing for `highlight` and `note`.

Writers MUST sort keyframes by `at`. Readers MUST NOT fail on unsorted keyframes: sort them (stable) and go on.
Keyframes with `at` beyond `duration` are kept, and never reached.

### 8.4 Seeking, looping and speed (normative for clients)

- A client MUST compute the state at the current position from the document alone, at the start of playback, after
  **every** seek, when repeat starts the recording over, and whenever the document changes. It MUST NOT depend on
  having seen earlier keyframes, and MUST NOT keep a count or queue of keyframes already "fired".
- During uninterrupted playback, when the position crosses a keyframe, the new state is again the state at the
  current position, not "apply that keyframe". Skipped or late keyframes then cannot leave the display wrong.
- A client SHOULD change the display **without** animation after a seek, and MAY animate changes caused by playback
  crossing a keyframe.
- Keyframe times are **media time**: positions in the recording itself. They are unaffected by playback speed, pitch
  change or crossfade, which therefore need no handling.

### 8.5 Time base and duration

Time 0 is the first sample of the recording after the decoder has removed encoder delay and padding as far as the file
declares it. Files that declare nothing can be off by tens of milliseconds, so authors SHOULD NOT rely on accuracy
better than 100 ms.

A timeline belongs to a **recording**, not to one file, but a different master, edit or encode of the same recording
can start earlier or later, and then every keyframe is wrong. `duration` lets a client notice: if the duration of the
audio it plays differs from `duration` by more than 1 second, the client SHOULD NOT apply the timeline automatically
(and MAY tell the user why, or offer to apply it anyway). A timeline without `duration` is always applied.

### 8.6 What a timeline must never do

- **Hide information.** A timeline changes what is *emphasised*. A client MUST keep the full credits and the full
  description of the recording reachable at all times, whatever the timeline shows.
- **Be required.** A recording without a timeline works normally; a client that does not understand timelines ignores
  the field.
- **Force motion.** `transition` is a hint. A client MUST treat every change as `"cut"` when the user has asked for
  reduced motion.

### 8.7 Layers

`presentation` is replaced as a whole by the first layer that has one (section 10.3), never merged track by track. A
user can therefore keep their own timeline in the personal layer, and a canonical one is never half-overwritten.

## 9. Extension fields

Anyone may add fields. The name keeps them from colliding.

### 9.1 Names

`field = [ namespace ":" ] name`

- `name`: lowercase letters, digits, `-` and `_`, starting with a letter, at most 64 characters.
- No namespace: a core field of this specification.
- `local:` is reserved for fields that belong to one user's library only. They MAY be exchanged, but a reader MUST
  NOT assume that `local:mood` means the same thing in two libraries.
- `shirabe:` is reserved for extensions defined by the Shirabe project.
- Any other namespace MUST be a domain name the author controls, written in lowercase, with at least one dot
  (`example.com:bpm-feel`). Control of the domain is what makes the name unambiguous, and nothing needs registering.

### 9.2 Meaning

Whoever owns a namespace defines its fields and may publish that definition anywhere. An application that does not
know a field MUST NOT reject the document. It SHOULD show the value as stored, and MUST preserve it (section 11).

### 9.3 Definitions

A document may carry the information an application needs to present and edit its extension fields:

```json
"definitions": {
  "local:mood": { "type": "text", "multiple": true, "label": "Mood" },
  "local:origin-story": { "type": "link", "label": "Where I found it" }
}
```

| Member | Required | Meaning |
|---|---|---|
| `type` | yes | One of `text`, `number`, `boolean`, `date`, `link`. |
| `multiple` | no | Default `false`. |
| `label` | no | Name shown to people. Defaults to the field name. |
| `description` | no | A sentence of help. |

A field with no definition is interpreted by its JSON type: string, number, boolean, or an array of one of them.
Objects without a definition are shown as raw JSON.

## 10. Layers and provenance

### 10.1 Layers

| Layer | What it holds | Who writes it |
|---|---|---|
| `canonical` | Facts about the recording: title, credits, releases, the artist's own presentation. | The artist, a publisher, or an instance that has been trusted for it. |
| `community` | Corrections, additions and context contributed by others. | Anyone the instance accepts contributions from. |
| `personal` | One user's own view: preferences, notes, private fields, a preferred title. | That user, and only that user. |

A personal document is private. It is never sent anywhere by the format, and **no canonical or community document may
change or replace it**.

### 10.2 Provenance

`source` describes where a document came from:

| Member | Required | Meaning |
|---|---|---|
| `kind` | yes | `user`, `artist`, `instance`, `import`. `artist` means the artist or their representative produced it. |
| `name` | no | Who: a display name. |
| `id` | no | A stable identifier of that someone, when there is one. |
| `origin` | no | For `import`: what it was imported from (an application, a file name, a URL). |
| `created` | yes | ISO 8601 UTC timestamp. |
| `updated` | no | ISO 8601 UTC timestamp of the last revision. |

### 10.3 Resolving several documents

The value of a field for a subject is found **field by field**:

1. Look through the layers in this order: `personal`, `canonical`, `community`, and last the tags embedded in the audio
   file itself (read by the application, section 13).
2. The first one that **has a value** for the field supplies it. A field has no value when it is absent, `null`, an
   empty string or an empty list.
3. A field that is a list (`credits`, `releases`, `artwork`, `video`, `links`) or a timeline (`presentation`) comes
   whole from the layer that supplies it, never merged item by item, so the result is never a mixture nobody wrote.

So the file's own tags fill exactly the fields that no document provides, and nothing else. A layer other than the
tags cannot say "this field is blank" in 0.2: an empty value counts as missing, and the next layer fills it.

The order of the layers is the recommendation of this specification. An application or instance with a reason may
choose differently, but the personal layer MUST always come first.

## 11. Preservation

These rules protect data when documents pass between applications.

1. A reader that modifies a document MUST write back every member, field and track it did not understand, unchanged.
2. A reader MUST NOT drop a field because its namespace or definition is unknown.
3. An application MUST NOT change a `personal` document except on behalf of its owner.
4. Removing a field is an explicit change (bump `revision`), never a side effect of re-saving.

## 12. Versioning

- `version` is `"MAJOR.MINOR"`. While MAJOR is 0, any version may change in ways that break readers; from 1.0 on,
  MINOR versions only add things and MAJOR versions may break.
- A reader MUST refuse a document with a MAJOR version it does not know. For a higher MINOR it SHOULD read what it
  understands and preserve the rest (section 11).
- `revision` counts the changes of one document, and so also the changes of the presentation it carries. It lets two
  copies of the same document be ordered.

## 13. Where documents live

The format says what a document contains. It can be kept in four places.

### 13.1 A library's database (informative)

**Shirabe's local library** keeps the personal layer in its own database (one row per field, with the value as JSON,
plus the field definitions) and builds documents from it when exporting. Scanned file tags stay in their own tables
and are never rewritten by this layer.

### 13.2 Sidecar file

A file named after the audio file with `.shirabe.json` added: `song.flac` has `song.flac.shirabe.json` in the same
folder. (The audio file's extension stays in the name, so `song.flac` and `song.mp3` do not share one.) It contains
either one document, or a JSON array of documents, for instance one per layer.

### 13.3 Embedded in the audio file

The same content (one document or an array, UTF-8 JSON, minified) as a custom tag named `SHIRABE_METADATA`:

| Container | Where |
|---|---|
| MP3 (ID3v2) | A `TXXX` frame with the description `SHIRABE_METADATA`, text encoded as UTF-8. |
| FLAC, Ogg Vorbis, Opus (Vorbis comments) | A comment `SHIRABE_METADATA`. |
| MP4 / M4A | A freeform atom `----:com.apple.iTunes:SHIRABE_METADATA`. |
| APEv2 | An item `SHIRABE_METADATA`. |
| Anything else | Not defined: use a sidecar file. |

A reader SHOULD refuse embedded values larger than 1 MiB. A timeline of a few hundred keyframes is about 20 KiB.

### 13.4 Rules common to both

- A document found in or next to an audio file applies to **the recording that file contains**, whatever its
  `subject.id`. A library whose own ids differ SHOULD keep the `subject.id` as an identifier of that recording.
- If the same layer comes from both the file and a sidecar, the one with the higher `revision` wins; on a tie, the
  sidecar, because it is the one a person can edit.
- Treat both exactly like any other document: size limits, the link rules of section 7.2, no trust.
- A client that loads the documents found with a file SHOULD NOT merge a `personal` one into its own user's personal layer by
  itself. The file may have come from someone else, and merging on every scan would bring back what the user removed. The
  client keeps it, shows it, and lets the user apply it.
- **Privacy.** Files and folders get shared. A `personal` document SHOULD NOT be embedded or written next to audio
  except when the user explicitly asks for that, because its notes and private fields would travel with the file.

A **server API** is a further home. It is not part of 0.2.

## 14. Reserved for later versions

These names are reserved and will be specified in their own versions, using the same envelope:

- Subjects: `release`, `artist`, `composition`.
- Core personal fields: `rating`, `notes`, `tags`.
- `annotations`, with timestamps and sections of a recording, and a matching `annotation` track in timelines.
- `lyrics`: text, timing, translations, and their licences.
- `signature`: a detached signature over a document, for federation.

## 15. Examples

**A personal document: a preferred title, a private field and a cover link.**

```json
{
  "format": "shirabe.metadata",
  "version": "0.2",
  "subject": { "type": "recording", "id": "0192f0a8-7c1e-7a53-9d0e-3b6f2a1c4d55" },
  "layer": "personal",
  "source": { "kind": "user", "created": "2026-11-22T18:04:00Z", "updated": "2026-11-22T18:30:12Z" },
  "revision": 3,
  "definitions": {
    "local:mood": { "type": "text", "multiple": true, "label": "Mood" }
  },
  "fields": {
    "title": "Example Song (my preferred title)",
    "local:mood": [ "late night", "driving" ],
    "artwork": [
      { "url": "https://example.com/art/cover-front.jpg", "role": "front", "mime": "image/jpeg",
        "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08" }
    ]
  }
}
```

**A canonical document from an artist, with credits, a licensed cover and a presentation timeline.** A guest vocalist
joins at 1:32.5 and leaves at 3:20, the cover changes for the bridge, and the guitarist is highlighted during the solo.

```json
{
  "format": "shirabe.metadata",
  "version": "0.2",
  "subject": {
    "type": "recording",
    "id": "0192f0a8-7c1e-7a53-9d0e-3b6f2a1c4d55",
    "identifiers": [ { "scheme": "isrc", "value": "QZ0000000001" } ]
  },
  "layer": "canonical",
  "source": { "kind": "artist", "name": "Example Artist", "created": "2026-03-02T09:00:00Z" },
  "revision": 2,
  "fields": {
    "title": "Example Song",
    "credits": [
      { "role": "artist", "artist": { "name": "Example Artist", "id": "0192f0a9-0000-7000-8000-000000000001" } },
      { "role": "featured", "artist": { "name": "Example Guest" } },
      { "role": "guitar", "artist": { "name": "Example Guitarist" }, "note": "recorded at home" },
      { "role": "mastering-engineer", "artist": { "name": "Example Engineer" } }
    ],
    "releases": [ { "title": "Example Album", "date": "2026-03", "disc": 1, "track": 4 } ],
    "artwork": [
      { "url": "https://example.com/art/cover-front.jpg", "role": "front", "mime": "image/jpeg",
        "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
        "rights": { "license": "CC-BY-4.0", "holder": "Example Artist" } }
    ],
    "video": [ { "url": "https://example.com/video/example-song.webm", "label": "Music video", "mime": "video/webm; codecs=\"vp9\"" } ],
    "links": [ { "url": "https://example.com/about-example-song", "label": "Why I wrote this" } ],
    "description": "Written on a night train. The guitar line is the sound of the carriage.",
    "presentation": {
      "duration": 236.4,
      "tracks": {
        "performers": [
          { "at": 0,
            "value": [ { "role": "artist", "artist": { "name": "Example Artist", "id": "0192f0a9-0000-7000-8000-000000000001" } } ] },
          { "at": 92.5, "transition": "fade",
            "value": [ { "role": "artist", "artist": { "name": "Example Artist", "id": "0192f0a9-0000-7000-8000-000000000001" } },
                       { "role": "featured", "artist": { "name": "Example Guest" } } ] },
          { "at": 200,
            "value": [ { "role": "artist", "artist": { "name": "Example Artist", "id": "0192f0a9-0000-7000-8000-000000000001" } } ] }
        ],
        "artwork": [
          { "at": 160, "transition": "fade",
            "value": { "url": "https://example.com/art/cover-bridge.jpg",
                       "sha256": "2c26b46b68ffc68ff99b453c1d30413413422d706483bfa0f98a5e886266e7ae" } },
          { "at": 200, "transition": "fade", "value": null }
        ],
        "highlight": [
          { "at": 120, "value": { "role": "guitar", "artist": { "name": "Example Guitarist" } } },
          { "at": 150, "value": null }
        ],
        "note": [
          { "at": 120, "value": "The solo is one take." },
          { "at": 150, "value": null }
        ]
      }
    }
  }
}
```

State at a few moments: at 10 s only the main artist is shown and the front cover; at 100 s the guest is also shown;
at 125 s the guitarist is highlighted with the note; at 170 s the bridge cover is shown. If the listener seeks from 10 s
straight to 170 s, the display is exactly the one at 170 s: guest shown, bridge cover, nothing highlighted. No keyframe
between is replayed.

**An extension field from a third party, with a definition other applications can use.**

```json
"definitions": {
  "example.com:tempo-feel": { "type": "text", "label": "Tempo feel", "description": "How the tempo feels, as opposed to the BPM." }
},
"fields": {
  "example.com:tempo-feel": "half-time"
}
```
