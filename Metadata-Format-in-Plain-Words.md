# Metadata Format in Plain Words

This is the friendly version. The exact rules are on [[Metadata Standard]]; this page explains the ideas, with examples you
can copy.

## Why a format at all?

The tags inside an MP3 or FLAC hold a title, an artist, an album and a few numbers. That is all they were made for.

Music has more: who played the guitar, who wrote the words, where the cover came from, what the artist wanted to say, your own
notes. Shirabe keeps that in small **documents**. A document is a plain JSON file, so any program (or you, with a text
editor) can read and write it, and nothing depends on Shirabe.

A document is about **one song** (the format calls it a *recording*), comes from **one source**, and sits in **one layer**.

## The smallest document

```json
{
  "format": "shirabe.metadata",
  "version": "0.2",
  "subject": { "type": "recording", "id": "0192f0a8-7c1e-7a53-9d0e-3b6f2a1c4d55" },
  "layer": "personal",
  "source": { "kind": "user", "created": "2026-11-22T18:04:00Z" },
  "revision": 1,
  "fields": {
    "title": "Example Song (my preferred title)"
  }
}
```

What the parts mean:

| Part | In plain words |
|---|---|
| `format`, `version` | "This is a Shirabe metadata document, version 0.2." Lets a program recognise it. |
| `subject.id` | The song's **identity**: a unique id, never a title or a file path (titles change, files move). |
| `layer` | Whose statements these are: `personal`, `canonical` or `community`. See below. |
| `source` | Where the document came from: you (`user`), the artist (`artist`), a service (`instance`) or an `import`. |
| `revision` | 1 for the first version, plus one for each change. Lets two copies be put in order. |
| `fields` | The actual information. This is the interesting part. |

You rarely write this by hand: Studio makes the envelope for you (*New document...*). But it is nice that you can.

## What can go in `fields`

These **core fields** have no prefix:

| Field | What it is |
|---|---|
| `title` | The song's title. |
| `credits` | Who did what (below). |
| `releases` | Where it was published: album title, date, disc, track number. |
| `artwork` | Pictures: front cover, back, booklet, disc, artist photo. |
| `video` | Videos of the song, such as a music video. |
| `links` | Other pages about the song: the artist's notes, an article. |
| `description` | A few words of context, in the author's own voice. |
| `presentation` | A timeline of what to show while the song plays. Specified, but not implemented yet. |

### Credits

A credit is a person and a role, not a free-text blob:

```json
"credits": [
  { "role": "artist",  "artist": { "name": "Example Artist" } },
  { "role": "guitar",  "artist": { "name": "Example Guitarist" }, "note": "uncredited" }
]
```

Known roles: `artist`, `featured`, `album-artist`, `vocals`, `guitar`, `bass`, `drums`, `keyboards`, `composer`, `lyricist`,
`arranger`, `producer`, `recording-engineer`, `mixing-engineer`, `mastering-engineer`. You can invent roles if you put a
domain in front (`example.com:theremin`).

Order matters: credits are shown in the order written. In the songs list, the **artist** and **featured** credits are shown
as "A", "A & B" or "A, B & C".

### Artwork and links

A cover is a **link**, not the picture itself:

```json
"artwork": [
  { "url": "https://example.com/cover.jpg", "role": "front",
    "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08" }
]
```

Why a link? Documents stay small, and the picture stays with whoever owns it. A few rules keep this safe:

- Only `https` links. Anything else is ignored.
- `sha256` (optional, recommended) is the picture's fingerprint. If the downloaded picture does not match, Shirabe throws it
  away, so a link cannot quietly change into something else.
- `rights` (optional) says who owns the picture and under what licence. A link is **not permission**: showing a picture to
  you is fine, republishing it is not.
- Downloading tells the website that someone looked, so there is a switch for it in *Settings → Connections*.

A **video** is a link too: `video` is a list of them, each with a `label`, and a player takes the first one it can play.
You still hear your own audio file. Shirabe downloads one when you choose *Video* for the song; the switch for that is
in *Settings → Connections*.

## Your own fields

Anyone can add fields. A name contains a prefix and a colon:

```json
"fields": { "local:mood": ["late night", "driving"] },
"definitions": { "local:mood": { "type": "text", "multiple": true, "label": "Mood" } }
```

- `local:` is for fields that belong to one person's library.
- `shirabe:` is for the project.
- Anything else is a **domain you own**, written in lowercase with a dot: `example.com:bpm-feel`. Nobody has to register
  anything; owning the domain is the proof.

`definitions` says what kind of value a field holds (`text`, `number`, `boolean`, `date`, `link`, one or several), so that
an editor can show the right control. A program that does not know a field must still **keep** it.

## Layers: whose word counts?

| Layer | What it is |
|---|---|
| `personal` | Yours. Private. No one else's document may change or replace it. |
| `canonical` | The facts, from the artist or publisher. |
| `community` | Corrections and extra context from other people. |

When Shirabe decides what to show for a field, it asks in this order and takes the first that has something:

> **your own** → **canonical** → **community** → **the file's own tags**

It is decided **field by field**, so a canonical title can sit next to the album from the tags. And lists such as credits
come **whole** from one layer, never mixed, so you never see a list nobody wrote.

(Shirabe does not yet use your *personal* documents to change what the songs list shows; it uses canonical and community ones.)

## Where a document lives

1. **In Shirabe's library**: your own fields.
2. **A sidecar file** next to the song: `Song.flac` has `Song.flac.shirabe.json`.
3. **Inside the audio file**, in a tag called `SHIRABE_METADATA`.

A file can hold one document or a list of them (for example one per layer).

A document found in or next to a file is about *the recording that file contains*, whatever id it names.

## Good manners for programs that edit documents

- Keep **everything** you do not understand and write it back unchanged: unknown fields, unknown prefixes, newer versions.
- Never silently remove a field. Removing is a change like any other.
- Do not touch a personal document except for its owner.
- Do not put a personal document next to a song or inside it unless the user asks. Folders get shared.

## The timeline (coming)

The `presentation` field will describe what to show while the song plays: a second singer appears, the title moves to
the next part of a medley, the cover changes, a guitarist is highlighted during a solo.

It is written as **state, not events**: "from 1:32 on, the performers are A and B." Whatever the position, the right display is
the one worked out from the document and the time. So seeking, repeating or speeding up never leaves the display wrong, and
nothing can be missed or played twice. A timeline never hides credits and never forces animation. The format is ready; the
player does not show timelines yet. (Lyrics are a separate thing that already works: see [[Lyrics]].)

## Try it

1. Open Shirabe, go to **Studio**, open **File** and choose **New document...**, pick a song and a layer.
2. Change the title, watch the status line turn green or red as you type.
3. Under **Save**, choose **Save as sidecar**, rescan, and look at the song's **Properties**: your document is listed there.

More: [[Song Details and Studio]], the exact rules in [[Metadata Standard]], and the reasons in [[Metadata Design Decisions]].
