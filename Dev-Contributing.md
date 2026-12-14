# Dev: Contributing

Thank you for wanting to help. This page is about how we like to work, so your change and the project fit together.

(These are the working habits of the project as it is today, collected from its brief and its history. If something here gets
in your way or is wrong, say so.)

## Before you start

- **Small things:** just open a pull request.
- **Bigger things** (a new page, a change to the database, to the metadata format, to what is stored or sent anywhere): please
  **describe the idea first** in an issue. Say what problem it solves, what it touches, and what simpler alternative you
  considered. Large changes are easier to agree on in words than in a diff.
- Look at what already exists before adding something. Many things have a place already ([[Dev Settings Modules]] for
  settings, [[Dev Views and View Models]] for screens).

## The principles

These come from the project brief (`CLAUDE.md`) and show up in review.

1. **Keep it simple.** The smallest change that fully solves the problem. No abstraction, option or configuration for a future
   nobody asked for. A short, readable function beats a clever one.
2. **Never lose people's data.** Notes, custom fields, settings, playlists and library organisation are never silently
   discarded or overwritten, not by a scan, an import, a migration or an update. Database changes are additive
   ([[Dev Library and Database]]). Code that edits documents keeps what it does not understand
   ([[Dev Metadata in Code]]).
3. **Keep the layers apart.** The UI does not know which storage or engine is behind an interface. The audio engine knows nothing
   about the UI. Things that come from files, from the artist or community, and what is personal stay separate.
4. **Be honest about limits.** If something is partial, experimental or untested, say so in a comment, the docs and the pull
   request. Do not hide unfinished work behind a success message. A mock is never presented as a feature.
5. **Respect rights and privacy.** Music, artwork and lyrics belong to someone. Anything that fetches from the network must be
   **optional, explained, and only on demand**. Do not add code that copies or republishes content on the strength of a link.
6. **Failing soft.** A broken file, a missing library or a bad theme shows a message or is skipped. It does not crash the app.

## Things that will not be accepted

- **Functionality behind a paywall**, unless there is a reasonable case for it, such as covering what the feature costs to
  run. Donations and paid cosmetic extras are fine.
- Engagement tricks: infinite feeds, nagging, dark patterns. Shirabe is not a social network.
- Telemetry or anything that sends what people listen to anywhere without being asked.

## Writing code

- **C# with nullable reference types on**; follow the style of the file you are in. `.editorconfig` sets the basics (spaces, 4 for
  C#, 2 for XML and JSON).
- **Comments say why**, not what. Do not restate the code. A comment that explains a surprise or a limit is gold.
- A **known shortcut** gets a comment in the same shape everywhere, so they can be found later:

  ```csharp
  // shortcut: read as UTF-8; lyrics in a legacy code page come out garbled, detect when someone reports it
  ```
- **Handle cancellation** in async work that can be long.
- **Catch what you expect**, by type (`IOException`, `UnauthorizedAccessException`, `JsonException`), and turn it into something
  the person can read. Do not catch everything to keep quiet.
- Bindings are compiled (`x:DataType`); colours are tokens; new animations go under `.motion`.

## Texts and translations

- Every text the person reads is a key in `Shirabe.Client/Resources/Strings.resx` (`Area_Name`) with a translator comment.
- Use `{0}` placeholders, and do not count nouns ("In the library: 5", not "5 songs"): `.resx` has no plural forms.
- Leave the other `Strings.*.resx` files alone; they come from Crowdin (`crowdin.yml`).
- Some screens (properties, Studio) still have English typed into them; moving those over is welcome.

## Releasing (maintainers)

1. Edit `version.txt`, the only place the version lives.
2. Tag `v<version>`. `.github/workflows/release.yml` builds the Windows, Linux and macOS packages and publishes the GitHub
   release (a pre-release if the version has a `-`). "Run workflow" by hand builds without publishing.
3. A tagged build needs the repository secrets `LASTFM_API_KEY` and `LASTFM_API_SECRET`.

Package managers that cannot let the app replace itself can build with `-p:SelfUpdate=false`.

## Tests

Logic gets tests; so does every bug fix (one that fails without the fix). See [[Dev Testing]]. A change is not done when it
compiles; it is done when you have looked at it working.

## Commits and pull requests

- The history uses short, lowercase, present-tense prefixes: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`. For example
  `feat: add lyrics settings page, word fill and group voices`.
- **One idea per pull request**, small enough to review. Say what changed, why, how you checked it, and **what it does not do**.
- Do not commit your own data, secrets or build output.

## A checklist you can paste into a pull request

- [ ] It does one thing, and I can say what in a sentence.
- [ ] `dotnet test` is green; new behaviour and fixes have tests.
- [ ] I tried it in the app on a scratch library, not my own music.
- [ ] No user data can be lost or overwritten by this (scan, import, migration, write).
- [ ] Anything that touches the network is optional and explained.
- [ ] New texts are in `Strings.resx` with a translator comment.
- [ ] The docs that describe it are updated (this wiki, `README.md`, comments).
- [ ] I said what is not done or not tested.

## Licence

Shirabe is under the **Apache License 2.0** (`LICENSE.txt`). By sending a change you agree that it is under the same licence.
The native audio libraries that come with Hibiki.Audio (FFmpeg, miniaudio and others) have their own licences; see
`NOTICE.txt`.

## Where to go next

Start with [[Dev Getting Started]] if you have not run it yet, then pick something from "Looking for something to do?" on the
[[Developer Guide]].
