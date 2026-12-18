# Dev: Metadata in Code

How the metadata format ([[Metadata Standard]]) is implemented, and where to put a change. Read
[[Metadata Format in Plain Words]] first if the terms are new.

## `Shirabe.Metadata`: the reference implementation

A library with **no dependencies on the rest of Shirabe**, in its own repository,
[zimavi/Shirabe.Metadata](https://github.com/zimavi/Shirabe.Metadata). The client uses it as a NuGet package
(version in `Directory.Packages.props`). To change it: change it there (the files and tests named below are in that
repository), release a new version (set `version.txt`, push the tag `v<version>`), then raise the version here.

| File | What it does |
|---|---|
| `MetadataDocument.cs` | A document. It **wraps the JSON object as it was read**, so everything it does not understand (newer members, unknown fields) is kept and written back unchanged. `TryParseFile` reads one document or a list; `Create` builds one; `ToJson` writes. Duplicate JSON members are refused. |
| `DocumentValidator.cs` | The rules of the standard, one by one. Produces a list of `DocumentProblem` (errors break the standard, warnings do not). |
| `FieldKey.cs` | Rules for field names (`title`, `local:mood`, `example.com:thing`). |
| `FieldDefinition.cs` | A field's type and whether it holds several values; validates a value against it; infers a definition from a value's shape. |
| `StandardVocabulary.cs` | The fixed names: layers, roles, link roles, tracks, version. |
| `SidecarFile.cs` | The sidecar's name (`song.flac.shirabe.json`) and `TryMerge`, which puts a document into an existing file, keeping other layers. |
| `DocumentTemplates.cs` | Valid starter documents for the *New document* button. |
| `Resolution.cs` | The "who wins" rules for the songs list: title, artists, album, cover link, link, field by field, from several documents. |

### Rules of thumb

- **Reading never judges.** `TryParseFile` only fails on broken JSON. A document that breaks the *standard* is still read, and
  `Validate()` says what is wrong. That is what lets Studio show and fix broken documents.
- **Never lose what you do not understand.** Edit the wrapped JSON, do not rebuild it from your own model.
- **Writing is validated.** Anything that writes a document to disk first checks it has no errors.

### Adding a validation rule

1. Find the matching section in the standard (and change the standard first if the rule is new).
2. Add the check to `DocumentValidator` with a clear message and a path (`fields.credits[2].role`) so the person can find it.
3. Add a test in `MetadataDocumentTests`: one valid case, one case that fails the rule, one that must stay valid. The existing
   tests have a case per rule, so follow the shape.

### Adding a core field

Update the standard, `StandardVocabulary.CoreFields`, the validator, and any code that reads it (`Resolution` for the songs
list, `DocumentTemplates` if a new document should start with it). Then tests for each.

## How the library uses it

The interfaces are in `Shirabe.Core/Metadata`:

- **`IMetadataStore`**: *your own* custom fields: definitions and per-song values (the personal layer).
- **`IDocumentStore`**: documents that come with a song: `GetDocumentsAsync`, `RefreshFromFileAsync` (re-read the sidecar and tag
  now), `ApplyAsync` (with a dry run), `WriteToFileAsync` (sidecar or embedded).
- **`IFileTags`**: everything in a file's tags, read-only, for the properties panel.

`LocalLibrary` implements them (see [[Dev Library and Database]]). The things worth knowing:

- Documents are stored **exactly as written**, with their origin (`sidecar`, `embedded`, `applied`) and layer, plus an error count.
- A scan **replaces** the `sidecar` and `embedded` documents of a file and never touches `applied` ones.
- **Personal documents found with a file are never merged into your fields on their own.** `ApplyAsync` does that, on request,
  after a preview.
- **Writing into an audio file** (`WriteEmbeddedAsync`) copies the file to the temp folder, writes the tag with ATL, reads it
  back, and restores the copy if the tag differs or the title, artist, album, numbers, duration or cover changed. It checks
  that the file can be opened for writing first, because ATL hides a sharing violation behind "could not save". If you change
  this code, keep the safety net and run `WriteDocumentsTests`, which use real FLAC and MP3 files.

## The UI side

| Where | What |
|---|---|
| `Shirabe.Client/ViewModels/PropertiesViewModel.cs` (+ `FieldEditorViewModel`, `FileDocumentViewModel`, `ApplyViewModel`) | The properties panel: your fields, the documents with the song, file tags, export. |
| `Shirabe.Client/Studio/` | Studio: opening and checking documents, the form editor (`StudioFormViewModel`, `StudioCustomFields`) over the JSON with live validation, choosing a song, applying. |

Studio is a folder of its own inside the client on purpose, so it could become a separate application later without untangling.
Everything in it is **local in, local out**: files on this computer; nothing is uploaded.

## A document's whole life, as an example

1. Studio: *New document...* → `DocumentTemplates.New(...)` → JSON in the editor, shown as a form.
2. You type (the form writes into the same JSON) → `MetadataDocument.TryParseFile` + `Validate()` on every keystroke → the status line.
3. *Save as sidecar* → `IDocumentStore.WriteToFileAsync(id, document, "sidecar")` → `SidecarFile.TryMerge` → temp file, swap →
   `RefreshFromFileAsync` stores the document again.
4. The songs list next loads → `GetTracksAsync` → `WithDocumentsAsync` → `Resolution.Resolve` → the new title is shown.

Next: [[Dev Lyrics Engine]].
