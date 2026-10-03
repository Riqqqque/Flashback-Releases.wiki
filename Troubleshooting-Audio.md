# Troubleshooting Audio

Fixes for missing sound, crackles, sync, separate tracks, app exclusion and voice commands.

## No desktop audio or no microphone

- **Check the switches.** System audio is on by default. The **microphone is off by default**: turn it on and pick your microphone in Settings.
- **Check the right device.** If you switched headsets or the Windows default device changed, open Settings and confirm the selected microphone, then pause and start the buffer.
- **Check Windows privacy settings.** Windows can block desktop apps from using the microphone. In Windows Settings, under Privacy & security > Microphone, make sure desktop apps are allowed.
- **Check the mute state.** A device muted in Windows or on the headset records silence.
- **Playing the clip somewhere else?** If **Add editable audio tracks** is on, see the next section.

## Only one audio track plays, or my mic is missing in a player

With **Add editable audio tracks** on, a saved clip contains three tracks: the normal audible mix first, then a named desktop-audio track and a named microphone track. Many players and websites play only the first track, which is the full mix, so the clip sounds normal everywhere. Use an editor that shows multiple tracks to work with them separately.

Separate tracks need both desktop audio and the microphone turned on. Discord copies and Cloud uploads always use the single mixed track, so they play everywhere.

## An excluded app is still audible

- **App exclusion needs Add editable audio tracks.** Turn that on first, then choose Discord, Spotify or the active browser to leave out.
- **The app's processes changed.** If an excluded app restarts or opens new processes, Flashback discards the affected buffer and refreshes capture rather than quietly saving audio you asked to leave out.
- **The sound reaches your microphone.** Exclusion removes an app from the *desktop* audio. If your speakers play it and your microphone hears it, it's in the mic track. Use headphones.
- **Virtual devices.** If an app's audio is routed through a virtual cable or mixer, it reaches Windows as that device's audio, not the app's.

## Crackling, popping or dropouts

First find out where the crackle is.

1. **Listen live.** If you hear it in your headset while playing, it's in the source, not the clip.
2. **Compare tracks.** If you use separate tracks, check whether it's only in the microphone or only in desktop audio.
3. **Run Capture health** on the clip (three-dot menu in the Library). It reports timing and audio sync from the file's packet timestamps, so you can tell a dropout from a player problem.

What Flashback does for you: it inserts silence only where an audio device genuinely missed samples, at the exact point they were missed, and it corrects device-clock gaps that virtual cables can cause, so those don't turn into drift.

If the crackle is in the clip but not live, these general Windows audio checks often help:

- Update the audio driver, and the chipset driver on desktops.
- In Windows Sound settings, give your playback and recording devices the same sample rate (for example, both 48 kHz).
- Turn off audio "enhancements" on the device for a test.
- Plug USB headsets directly into the PC rather than through a hub.
- If you use a virtual cable or mixer, record one session with your physical device to compare.
- Try a lighter preset for one session, to rule out a PC that's out of headroom.

If none of that helps, send a report saying when the crackle happens and which device it's on, with [[Diagnostics|Diagnostics-and-Logs]] attached.

## Audio out of sync

1. **Run Capture health** on the clip. If it reports good sync, the player is the likely cause; try another player.
2. **Update to 0.7.41 or later.** Since 0.7.41, replays joined from several segments keep mixed audio aligned at every join.
3. **Virtual devices.** Flashback corrects device-clock gaps from virtual cables, but a physical device is the cleanest test.
4. **Bluetooth headsets** add their own delay to what you *hear* live; that delay isn't in the recording.

See [[Audio and video sync|Audio-Video-Sync]] for how sync is kept.

## Desktop sound in my microphone track

Flashback opens only the microphone input, but that input can still contain desktop audio when:

- the "microphone" is a virtual mic or a Stereo Mix-style input,
- your speakers play into a physical microphone.

Headphones and a physical microphone give the cleanest separation.

## Voice commands

**They don't trigger**

- Voice commands are **off by default**. Turn them on in Settings and select your microphone.
- Say the phrase clearly: "Flashback clip", "Flashback save", "Flashback screenshot", optionally starting with "Hey". A short pause between "Flash" and "back" is fine.
- "Flashback upload" works only when **Voice: "Flashback upload"** is also on in the Cloud tab's upload settings.
- A short cooldown prevents duplicate triggers, so a second command right after the first may be ignored.

**They trigger by themselves**

- Speaker sound reaching your microphone, or a virtual mic carrying desktop audio, can contain the phrase. Use headphones or a physical mic.

**My command is audible in the clip**

- If microphone recording is on for clips, your spoken command is recorded like anything else you say. Recognition itself stays in memory: Flashback never stores, uploads or logs voice samples.

---

**Related pages:** [[Audio and video sync|Audio-Video-Sync]] · [[Troubleshooting]] · [[Diagnostics and logs|Diagnostics-and-Logs]]
