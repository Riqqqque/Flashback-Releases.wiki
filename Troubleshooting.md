# Troubleshooting

Find your symptom below and follow the link. Most problems have a quick fix, and none of the fixes on these pages touch your saved clips.

## Find your problem

| Symptom | Go to |
|---|---|
| Pressing the save shortcut does nothing | [Recording: shortcut does nothing](Troubleshooting-Recording#the-save-shortcut-does-nothing) |
| Black clip, or the wrong monitor recorded | [Recording: black or wrong screen](Troubleshooting-Recording#black-video-or-the-wrong-monitor) |
| A capture border appears | [Recording: capture border](Troubleshooting-Recording#a-capture-border-appears) |
| "Performance warning" or uneven clips at high FPS or 4K | [Recording: performance warning](Troubleshooting-Recording#performance-warning-or-uneven-high-fps-clips) |
| Codec shows H.264 although HEVC is selected | [Recording: encoder fallbacks](Troubleshooting-Recording#hevc-switched-to-h264) |
| AMD: capture restarted a few minutes into a session | [Recording: AMD notes](Troubleshooting-Recording#amd-graphics) |
| A clip ends a little before I pressed save, or has a gap | [Recording: recovered clips](Troubleshooting-Recording#a-clip-ends-before-i-pressed-save) |
| Replay buffer drive is full | [Recording: disk space](Troubleshooting-Recording#the-buffer-drive-is-full) |
| Game not recognized, or clips filed under Desktop | [Recording: game detection](Troubleshooting-Recording#game-not-recognized-or-filed-under-desktop) |
| Older clips disappeared | [Storage limit](Storage-Limit#if-older-clips-disappeared) |
| The Library says it can't read the clip folder | [Library](Library#whats-in-the-library): use **Try again**, **Open folder** or **Choose another folder**; recording carries on |
| The input overlay isn't in my saved clip | By design: it's added when you export. See [Overlays](Overlays#add-or-remove-it-on-export) |
| "Flashback shortcut unavailable" notice | [Shortcuts: conflicts](Shortcuts#conflicts-are-caught-before-they-bite) |
| Picture late against sound in a Windows player | [Audio and video sync](Audio-Video-Sync#where-a-saved-clip-starts-080) |
| No sound, no microphone, or the wrong headset recorded | [Audio: no sound](Troubleshooting-Audio#no-desktop-audio-or-no-microphone) |
| Crackling, popping or dropouts, or "Your microphone is dropping audio" | [Audio: microphone dropouts and crackle](Troubleshooting-Audio#my-microphone-drops-out-or-crackles) |
| Can't hear my voice or the game separately in an editor | [Audio: editable tracks](Troubleshooting-Audio#only-one-audio-track-plays-or-i-cant-adjust-my-voice) |
| Audio out of sync | [Audio: sync](Troubleshooting-Audio#audio-out-of-sync) |
| Excluded app still audible | [Audio: app exclusion](Troubleshooting-Audio#an-excluded-app-is-still-audible) |
| Voice commands don't trigger, or trigger by themselves | [Audio: voice commands](Troubleshooting-Audio#voice-commands) |
| Tray says **Voice controls · Needs attention** | [Voice commands: troubleshooting](Voice-Commands#troubleshooting) |
| Windows SmartScreen warns about the installer | [Install: SmartScreen](Troubleshooting-Updates-and-Install#windows-smartscreen-asks-me-to-confirm) |
| Check for updates fails, loops, or offers Download installer | [Updates: repair](Troubleshooting-Updates-and-Install#an-update-wont-install) |
| "Flashback could not start" | [Install: won't start](Troubleshooting-Updates-and-Install#flashback-could-not-start) |
| Two copies of Flashback in Installed apps | [Install: two copies](Troubleshooting-Updates-and-Install#two-copies-in-installed-apps) |
| Going back to an older version | [Install: going back](Troubleshooting-Updates-and-Install#going-back-to-an-older-version) |
| The Cloud tab says Cloud isn't open yet | [Cloud: not open](Troubleshooting-Cloud#the-cloud-tab-says-cloud-isnt-open) |
| Can't sign in to Cloud, or an upload is paused | [Troubleshooting Cloud](Troubleshooting-Cloud) |
| "Try again tomorrow" in Cloud | [Cloud: daily limits](Troubleshooting-Cloud#try-again-tomorrow) |
| Deleted my Cloud account and want it back | [Cloud: deleting your account](Troubleshooting-Cloud#deleting-your-cloud-account) |
| Link doesn't preview in Discord, or friends can't see a clip | [Troubleshooting Cloud](Troubleshooting-Cloud) |

## Before you ask for help

A good report gets a fix faster. Have these ready:

1. **Your Flashback version.** It's shown in the Flashback window's sidebar and in **Settings > App updates**. The **Report a bug** button there fills it in for you.
2. **The game**, and whether it was windowed, borderless or fullscreen.
3. **What you pressed** and what happened instead.
4. **Your recording settings**: preset, resolution, frame rate, codec, capture method and display.
5. **Your graphics card** (NVIDIA, AMD or Intel) and whether a laptop has two GPUs.
6. **Diagnostics, if asked.** Use the **Diagnostics** button at the bottom of **Settings**, check the redacted text, then copy or save it. Don't send raw log files. See [[Diagnostics and logs|Diagnostics-and-Logs]].

Then use the [support form](https://flashbk.gg/support). Every message gets a reference number, and a person replies by email within two business days. More options are on [[Getting help|Getting-Help]].

## Quick fixes that solve a lot

- **Update to the latest version.** Many issues are already fixed. Open the window and use **Check for updates**, or install the current version from [flashbk.gg](https://flashbk.gg). Installing over the top keeps clips and settings.
- **Update your graphics driver.** Capture and hardware encoding run through it.
- **Pause and start the buffer** from the tray after changing displays or audio devices.
- **Try the Balanced preset at 60 FPS** to rule out a profile that's too demanding.
- **Run Capture health** on a problem clip (three-dot menu in the Library) to see whether the file's timing and sync are actually off.

---

**Related pages:** [[FAQ]] · [[Known limitations|Known-Limitations]] · [[Getting help|Getting-Help]]
