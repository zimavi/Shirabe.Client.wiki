# Settings

Click **Settings** at the bottom of the sidebar. The list on the left has the pages, the page you picked is on the right.
Every change is saved at once; there is no Save button.

(The lyrics and queue panels slide over the right side of the window. If they are open they cover part of the Settings page,
so close them to reach everything.)

## General

- **Resume last session**: when Shirabe starts, bring back the last song (paused, where you left it), the volume, shuffle
  and repeat. Turn it off to start fresh every time.

## Appearance

- **Theme**: *Dark*, *OLED* (true black, for OLED screens), and any theme of your own (below).
- **Follow the cover**: tints the accent colour (sliders, the play button, highlights) from the cover of the song that is
  playing, and fades between songs. Off keeps the theme's own accent.
- **Reduce motion**: turns off fades and slides, including the lyrics scrolling. Use it if animation bothers you.

### Your own theme

A theme is a small JSON file. Put it in the `themes` folder in `%LOCALAPPDATA%\Shirabe` (make the folder if it is not there)
and restart Shirabe. It appears in the theme list.

```json
{
  "name": "Midnight Blue",
  "accent": "#5AA9FF",
  "background": "#0B1020",
  "sidebar": "#10172B",
  "surface": "#18213B"
}
```

Only `name` is required. Any colour you leave out comes from the Dark theme. The colours you can set:

| Key | What it colours |
|---|---|
| `accent` | Highlights, the play button, sliders |
| `background` | The window |
| `sidebar` | The sidebar and the bottom bar |
| `surface`, `surfaceHover` | Cards, rows, and what they look like under the mouse |
| `divider` | Thin separating lines |
| `textPrimary`, `textSecondary` | Normal text, and quieter text |
| `track` | The empty part of a slider |

Colours are written `#RRGGBB`. Themes are meant to be dark ones: light themes are not supported yet. A file that cannot be
used is listed under the theme picker with the reason, instead of failing quietly.

## Lyrics

See [[Lyrics]] for what these do.

- **Text size**
- **Background vocals**
- **Break markers**
- **Highlight delay**

## Connections

- **Show what I'm listening to** (Discord): shows the song as a "Listening to" card on your Discord profile while it plays,
  with the title, artist, album and a progress bar, and a small picture for playing, paused or on repeat. Needs the Discord
  program to be running. If the song's metadata has a link, the card gets a button for it (other people see it; you do not).
- **Look up album covers online**: for that Discord card, Shirabe can ask Apple's iTunes search for a cover (it sends the
  artist and album *names* only). If the song's own metadata names a cover, that is used instead.
- **Download linked artwork**: if a song's metadata points to a cover on a website, Shirabe downloads it when the song is
  shown and keeps a copy. The website can see that someone looked. On by default.
