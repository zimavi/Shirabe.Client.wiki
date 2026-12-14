# Dev: Library and Database

`Shirabe.Library` is the local music library: a SQLite database filled by scanning folders. This article covers what is in it,
how scanning behaves, and how to change the database **without hurting anyone's data**.

## The model

Everything has a **GUID v7** id, generated in code. Names and paths are never identity, because titles change and files move.

| Table | Entity | What it is |
|---|---|---|
| `Recordings` | `Recording` | One song (one performance of it). Title, duration, cover file name. |
| `MediaSources` | `MediaSource` | Where a recording's audio can be opened from: a **URI** (`file:///C:/Music/a.flac`), size, modified time, `IsMissing`, `ScannerVersion`, `SidecarStamp`. |
| `Releases` | `Release` | An album, EP, single. |
| `ReleaseTracks` | `ReleaseTrack` | A recording's place on a release (disc and track number). |
| `Artists` | `Artist` | A name. |
| `ArtistCredits` | `ArtistCredit` | Who did what, with a role (`artist`, `album-artist` so far) and an order. |
| `MetadataDefinitions` | `MetadataDefinition` | What a custom field is (name, type, one or several values), shared by all songs. |
| `MetadataEntries` | `MetadataEntry` | **Your** value of a custom field for one song (layer, key, JSON value). |
| `MetadataDocuments` | `StoredMetadataDocument` | A metadata document kept exactly as written, with its origin (`sidecar`, `embedded`, `applied`) and layer. |
| `Playlists`, `PlaylistEntries` | `Playlist`, `PlaylistEntry` | Your playlists and their songs in order. |
| `Plays` | `PlayEntry` | The listening history. |
| `MusicFolders` | `MusicFolder` | The folders you added, for rescanning. |
| `PluginCovers` | `PluginCover` | Covers that plugins supplied. |

The entities are in `Model/Entities.cs` and `Model/Metadata.cs`. Because a source is a URI and not a path, a remote source can
be added later without changing the schema.

Two groups of tables are worth keeping apart in your head:

- **Scanned data** (recordings, sources, releases, artists, credits, and the documents with origin `sidecar` and `embedded`):
  a rescan may rewrite it.
- **Your data** (`MetadataDefinitions`, `MetadataEntries`, documents with origin `applied`, playlists, the history): a rescan **never touches it**.

## One class, several files

`LocalLibrary` implements several Core interfaces, so it is split by topic (it is a `partial` class):

| File | Topic |
|---|---|
| `LocalLibrary.cs` | Opening, the song list, scanning |
| `LocalLibrary.Metadata.cs` | Custom fields (`IMetadataStore`) and file tags (`IFileTags`) |
| `LocalLibrary.Documents.cs` | Documents: reading, applying, writing to files (`IDocumentStore`) and merging them into the song list |
| `LocalLibrary.Artwork.cs` | Downloading linked covers (`IArtworkLinks`) |
| `LocalLibrary.Albums.cs`, `.Artists.cs`, `.Folders.cs` | The album and artist pages, and the music folders |
| `LocalLibrary.Playlists.cs`, `.PlaylistFiles.cs` | Playlists and M3U files |
| `LocalLibrary.History.cs`, `.PluginCovers.cs`, `.Remove.cs` | Listening history, plugin covers, removing songs |
| `TagReader.cs` | The **only** place that uses ATL (tags, covers, lyrics in tags, writing the `SHIRABE_METADATA` tag) |
| `ArtworkCache.cs` | Cover files, named by the hash of their content |
| `ReplayGainReader.cs` | A song's ReplayGain tags, for volume normalization |
| `LocalLyricsSource.cs` | Lyrics from files next to a song and from tags (see [[Dev Lyrics Engine]]) |

Keeping ATL inside `TagReader` means the tag library could be swapped without touching anything else.

## How a scan works

`ScanFolderAsync(folder)`:

1. Lists the audio files (extensions in `AudioFiles.Extensions`, in Core).
2. Loads what the database already knows about that folder **without change tracking** and refers to it by id. (An early version
   tracked everything and became quadratic: a rescan of 6000 files took 9 seconds. It is a few hundred milliseconds now.)
3. For each file: if size, modified time and `ScannerVersion` are unchanged, skip the file (but check whether its sidecar
   changed, using `SidecarStamp`). Otherwise read the tags, update or add the recording, find or create the artist and release,
   save the cover, and read the documents next to and inside the file.
4. Saves in batches of 200 and clears the change tracker each time.
5. Marks files that were not seen as `IsMissing`. **A scan never deletes rows**, because personal data hangs off them. Only
   removing a song from the library does (`LocalLibrary.Remove.cs`), and that never touches the file.

A file that cannot be read is reported in the result and does not stop the scan. So is a document that cannot be read.

### `ScannerVersion`

If a new version of Shirabe starts reading something new from files (covers, then documents), bump `ScannerVersion` in
`LocalLibrary.cs`. Files scanned by an older version are then read once more even if they did not change, so existing libraries
pick the new data up without the user doing anything.

## What the song list shows

`GetTracksAsync` builds `TrackSummary` rows from the recordings, then lets documents speak
(`WithDocumentsAsync`): for songs with a valid **canonical** or **community** document it replaces the title, the artists, the
album and the cover link, in the order described on [[Metadata Format in Plain Words]]. Tags stay as the fallback. It is worked
out **when the list is read, not stored**, so a document that goes away needs no clean-up. Personal documents are not merged.

## Changing the database

This is where to be most careful, because the file is a person's data.

### Add a migration

1. Change the entities or the model in `LibraryDbContext`.
2. From the repository folder:

   ```
   dotnet tool install --global dotnet-ef        # once
   dotnet ef migrations add AddSomething --project Shirabe.Library --output-dir Migrations
   ```

   (`DesignTimeDbContextFactory` exists only for this command; it points at a throwaway `design-time.db`.)
3. **Read the generated file.** It should only add: a table, a nullable column, an index.
4. Commit the migration, its `.Designer.cs` and the updated `LibraryDbContextModelSnapshot.cs` together.

### Rules for migrations

- **Additive.** New tables and new nullable columns (or columns with a default) are safe. Dropping or rewriting a column that
  holds scanned data needs a very good reason; dropping one that holds the *person's* data does not happen.
- **Never edit a migration that has shipped.** Add another.
- Tables with the person's data use `Restrict` for their foreign keys, so deleting a recording cannot silently delete their notes.
- `LocalLibrary.Open` **copies the database to `library.db.bak-<timestamp>` before applying a migration** to an existing
  database. That is the safety net. Keep it.
- A migration test: `Shirabe.Tests` has tests that open a library file made by an older version and check that nothing is lost.
  Copy that pattern for a risky change.

## Writing your own query

Use `await using var db = new LibraryDbContext(_options);` (one short-lived context per operation, as the existing methods do),
`AsNoTracking()` for reads, and project to the shape you need with `Select`. `EF.Functions.Collate(x, "NOCASE")` gives
case-insensitive sorting in SQLite.

Next: [[Dev Playback]].
