# Developer Guide

Welcome, and thank you for looking. These pages are short articles meant to get you from "I cloned it" to "I changed
something" without reading the whole code first. Read the first two, then jump to whatever you want to touch.

## The 60-second version

- Shirabe is a **C# / .NET 10** desktop app with an **[Avalonia](https://avaloniaui.net/) 12** interface.
- Audio plays through **BASS** (via ManagedBass). The library is **SQLite** through Entity Framework Core. Tags are read with **ATL**.
- Everything is wired **by hand** in one place (`App.axaml.cs`), with small interfaces in `Shirabe.Core` between the parts. No
  dependency injection container.
- The UI follows MVVM. A `FooViewModel` is shown by the `FooView` next to it, found by **name**.
- It is tested with xunit v3: **700+ tests**, and most of the app's logic can be tested without a window.
- It ships for Windows, Linux and macOS, packaged with Velopack, nfpm and dmgbuild by a GitHub workflow.

## Read in this order

1. [[Dev Getting Started]]: build it, run it, run the tests, see the logs.
2. [[Dev Architecture]]: the projects, who may know about whom, and where things start.

## Then pick what you need

| I want to... | Read |
|---|---|
| understand view models, views, panels and pages | [[Dev Views and View Models]] |
| add a setting or a settings page | [[Dev Settings Modules]] |
| change colours, styles, icons, animation | [[Dev Themes and Styles]] |
| touch songs, scanning or the database | [[Dev Library and Database]] |
| touch playback, the queue or the player bar | [[Dev Playback]] |
| work on metadata documents, Studio or properties | [[Dev Metadata in Code]] |
| work on lyrics | [[Dev Lyrics Engine]] |
| write a plugin | [[Dev Writing Plugins]] |
| change how plugins are loaded and gated | [[Dev Plugin Host]] |
| write or run tests, or check a change in the real app | [[Dev Testing]] |
| send a change | [[Dev Contributing]] |

## Things worth knowing before you start

- **User data is sacred.** Notes, fields and settings are never overwritten or dropped by a scan or an import. Many design
  choices exist because of this. [[Dev Contributing]] lists the rules.
- **Keep it simple.** A small, readable change beats a clever one, and a new abstraction needs a real reason.
- **Be honest about limits.** If something is partial, say so in the code and the docs (there is a comment style for it).
- The project brief, `CLAUDE.md` in the repository, tells the long story of where Shirabe is meant to go: a music platform that
  treats credits, context and lyrics as first-class, with local music as a first-class citizen. Today only the local player
  exists.

## Looking for something to do?

Good starting points, roughly from small to bigger:

- A new **setting** or **settings page** ([[Dev Settings Modules]]).
- A new **theme** colour or a nicer default ([[Dev Themes and Styles]]).
- Lyrics: translations from TTML files, or an online source ([[Dev Lyrics Engine]] explains where it plugs in).
- The **Albums**, **Artists** and **Playlists** pages (the sidebar shows them disabled).
- Editing the title, artist and album of a song in the properties panel.
- macOS: storing the Last.fm sign-in in the Keychain (there is an `ISecretStore` for Windows and Linux).
- macOS: find out why lyrics drift with playback speed control on and Keep pitch off ([[Dev Lyrics Engine]]).
