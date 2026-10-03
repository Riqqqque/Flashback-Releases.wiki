# Naming and Organization

Flashback names and files every clip and screenshot for you, using the game you were playing. You can change the folder, the names, the patterns and how games are recognized. This page explains the defaults, every option in **Settings > Naming & organization**, and how game recognition works.

## The default layout

```
Videos\Flashback\
├─ Elden Ring\
│   ├─ Elden Ring 2026-10-03 21-14-07.mp4
│   └─ Elden Ring screenshot 2026-10-03 21-15-40.png
├─ Counter-Strike 2\
│   └─ Counter-Strike 2 2026-10-03 22-02-11.mp4
├─ Desktop\
│   └─ Desktop 2026-10-03 18-30-02.mp4
└─ Montages\
    └─ Montage 2026-10-04 12-00-00.mp4
```

- Clips from a recognized game go into a folder named after that game.
- Anything else (the desktop, a browser, a video player) goes into the **Desktop** folder with the **Desktop** label.
- A montage of clips from one game goes into that game's folder; a montage that mixes games goes into **Montages**.

## How a game is recognized

Flashback looks at the **foreground window on the display it's recording**, in windowed, borderless or fullscreen mode.

1. Common game executables are recognized directly by name.
2. Other fullscreen windows are recognized when their program lives in a known game installation folder (for example a game library folder from a launcher).
3. Browsers, launchers, chat apps, Windows itself and Flashback are never treated as games.

Recognition reads only the game's file path. It never reads or touches the game's memory.

It checks continuously for the status display, and again at the moment you save, so a clip is labelled with what's in front of you right then. Alt-tabbing away doesn't carry the old game's name onto a desktop clip. A game on your second monitor is recognized as long as that's the display Flashback is recording.

## Settings > Naming & organization

| Setting | Default | What it does |
|---|---|---|
| **Detect games for capture names** | On | Uses the foreground game's name in capture names. Off: every capture uses the desktop label. |
| **Create a separate folder for each game** | On | Sorts captures into a folder per game, plus the desktop folder. Off: everything goes straight into your clip folder. |
| **Desktop label** | Desktop | The name used when no game is recognized. |
| **Desktop folder** | Desktop | The folder for non-game captures when per-game folders are on. |
| **Replay filename pattern** | `{game} {date} {time}` | How clips are named. |
| **Screenshot filename pattern** | `{game} screenshot {date} {time}` | How screenshots are named. |
| **Custom game names** | (empty) | Your own names and folders for specific games. |

The two switches are independent, so you can keep game names in filenames but use one flat folder, or the other way round.

## Filename patterns

Build a pattern from plain text and these tokens:

| Token | Becomes | Example |
|---|---|---|
| `{game}` | The game's display name, or your desktop label | `Elden Ring` |
| `{process}` | The program's name without `.exe` | `eldenring` |
| `{date}` | Date saved, year-month-day | `2026-10-03` |
| `{time}` | Time saved, 24-hour with hyphens | `21-14-07` |
| `{timestamp}` | Date and time together, compact | `20261003-211407` |
| `{duration}` | Length in whole seconds | `30` |

Examples:

| Pattern | Result |
|---|---|
| `{game} {date} {time}` | `Elden Ring 2026-10-03 21-14-07.mp4` |
| `{timestamp} {game}` | `20261003-211407 Elden Ring.mp4` |
| `{game} - {duration}s - {date}` | `Elden Ring - 30s - 2026-10-03.mp4` |

The **PREVIEWS** area shows what your pattern produces before you apply it. Flashback checks the pattern first: an unknown token or a stray `{` or `}` is reported instead of saved. Characters Windows doesn't allow in file names are replaced with `-`, and very long names are shortened. If a file with the same name already exists, Flashback picks a new name rather than overwrite it.

## Custom game names

Use **Custom game names** to rename a game, give it a different folder, or name a game Flashback labels in a way you don't like. Write one rule per line:

```
process name = display name | folder name
```

For example:

```
cs2 = Counter-Strike 2 | CS2 Clips
eldenring = Elden Ring
# lines starting with # are ignored
```

- The process name is the program's file name; `.exe` is optional.
- The folder name is optional. Leave out `| folder name` and the folder uses the display name.
- Each process can have only one rule. If a line can't be read or repeats a process, Flashback tells you which line to fix.

The display name is what `{game}` becomes; the folder name is where those captures go.

## Choose your clip folder

Your clip folder is `%USERPROFILE%\Videos\Flashback` unless you change it in **Settings > Storage & shortcuts**. If you pick a folder that already holds other media, Flashback offers to use a **Flashback** subfolder so your own files stay separate. The [[storage limit|Storage-Limit]] only ever removes captures Flashback made, never other files in that folder.

Your clips live outside the app's install folder, so updating or uninstalling Flashback never removes them.

## Related pages

[[Library]] · [[Per-Game Profiles|Per-Game-Profiles]] · [[Screenshots]] · [[Instant Replay|Instant-Replay]]
