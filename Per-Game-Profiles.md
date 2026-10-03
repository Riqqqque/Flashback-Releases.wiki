# Per-Game Profiles

A per-game profile gives one game its own recording quality and replay length. Flashback switches to it automatically when that game is recognized, and goes back to your global settings when you're done. This page covers setting one up and how switching works.

## Why use one

Different games want different settings:

- A fast shooter might want **High motion** (1080p at 120 FPS) and a short 30-second replay.
- A slower, scenic game might want **Quality** (1440p at 60 FPS) and a longer replay for whole encounters.
- Everything else (the desktop, other apps, games without a profile) keeps your global settings.

## Create a profile

1. Start the game so Flashback recognizes it. Game recognition must be on (see [[Naming and Organization|Naming-and-Organization]]).
2. Open **Settings > Video**. The profile card is titled **Profile for** followed by the game's name.
3. Turn on **Use a profile for this game**.
4. Pick a **Quality** preset and a **Replay length** for this game.
5. Apply your settings.

The card then shows the profile's preset and replay length, followed by **applies automatically**. If no recognized game is open, the card asks you to open one first.

### What a profile can set

| Setting | Choices |
|---|---|
| **Quality** | Competitive, Balanced, Quality, High motion |
| **Replay length** | The preset lengths, from 15 seconds to 5 minutes |

Everything else (codec, capture method, audio, display, shortcuts, naming) follows your global settings. The presets are described on [[Recording Quality and Presets|Recording-Quality-and-Presets]].

## Manage profiles

- **Remove this game**: removes the open game's profile and returns it to global settings after you apply.
- **Clear all**: removes every saved profile, including games that aren't open right now. Flashback asks you to confirm.
- The card shows a count such as **3 SAVED · 2 ACTIVE**, so you can see how many profiles exist and how many are switched on.

## How Flashback matches a game

- **Exact executable.** A profile belongs to one game's exact program file, so a profile for one game never leaks onto another.
- **Shared hosts.** Some games run inside a shared program, such as Java. For those, the profile also needs the recognized game name, so a profile for one Java game doesn't apply to every Java program.
- **Safe fallback.** If a profile is invalid or the match is ambiguous, Flashback uses your global settings rather than guessing.

## Switching without losing your replay

Changing quality means restarting capture, which would normally throw away the replay you've built up. Flashback avoids doing that needlessly:

- **Switching between two recognized games** goes straight from one profile to the other.
- **Alt-tabbing out** to the desktop, a browser or Discord doesn't drop the profile. There's a short grace period, and after that the profile stays as long as the game's process is still running. A long alt-tab doesn't keep flipping capture back and forth.
- **When the game closes** and the desktop is in focus, capture returns to your global settings.

Clip names and folders always follow whatever is in the foreground at the moment you save. If you save while alt-tabbed to the desktop, the clip is filed under Desktop, even though the game's profile is still recording.

## Related pages

[[Recording Quality and Presets|Recording-Quality-and-Presets]] · [[Naming and Organization|Naming-and-Organization]] · [[Instant Replay|Instant-Replay]]
