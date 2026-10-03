# Audio

Flashback records the sound playing on your PC and, if you want, your microphone. By default everything goes into one mixed track that plays anywhere. You can also add separate, editable tracks and leave Discord, Spotify or your browser out of your clips. This page covers every audio option in **Settings > Audio**.

## The basics

| Setting | Default | What it does |
|---|---|---|
| **Record game and desktop audio** | On | Records the sound playing through Windows: games, voice chat, music, browser audio. |
| **Include my microphone** | Off | Adds your selected microphone to saved replays. |
| **Microphone** | Default microphone | Which mic to record. |
| **Add editable audio tracks** | Off | Adds separate desktop and microphone tracks for editing. |
| **Audio to leave out** | None | Removes Discord, Spotify or browser audio from clips. Needs editable tracks. |

Saved clips use AAC audio in the MP4.

## Which output gets recorded

Desktop audio comes from your **Windows default playback device**, the one selected in Windows under **Settings > System > Sound > Output**. Flashback doesn't have its own output picker. To record a different output (say, headphones instead of speakers), make it the Windows default.

If you switch default devices while Flashback is running, save a short test clip to check the result. Some setups route audio through more than one device (for example a virtual cable plus real speakers); Flashback records the default device once, so the same sound isn't doubled.

## Pick your microphone

1. Turn on **Include my microphone**.
2. Under **Microphone**, choose a specific mic, or **Default microphone** to follow whatever Windows uses as its default input.

If the mic you chose isn't plugged in, it stays selected and shows as not connected, rather than Flashback quietly switching to a different one. Plug it back in and it's used again.

The microphone for [[voice commands|Voice-Commands]] is chosen separately, under **Listening microphone**, so you can record one mic and give commands on another.

## One mixed track (default)

With editable tracks off, your desktop sound and microphone are mixed into a single track. That's what you want for sharing: it plays the same in every player, on Discord and in a browser.

## Editable audio tracks

Turn on **Add editable audio tracks** when you want to edit sound later. It needs both desktop audio and the microphone turned on. Each clip then carries:

| Track | Contains |
|---|---|
| 1 (default) | The normal mix, exactly what you'd hear without editable tracks |
| 2, "Game and desktop" | Desktop audio only |
| 3, "Microphone" | Microphone only |

The extra tracks are named, so a video editor shows which is which. Most media players play only the first track, the normal mix, so your clips still sound right everywhere. Share copies (Discord copies and Flashback Cloud uploads) use only the mixed track.

While recording, the separate tracks are kept as temporary files inside Flashback's private buffer folder, never in your clip folder.

## Leave Discord, Spotify or your browser out

With editable tracks on, **Audio to leave out** lets you remove any combination of:

- **Discord**: keep your friends' voices out of clips.
- **Spotify**: keep music out (handy for copyright).
- **Browser**: the active browser family, such as a video playing in the background.

Removed apps are left out of both the normal mix and the desktop track. Game sound and your microphone stay. Flashback does this with Windows' per-app audio capture, and the extra per-app capture only runs for the apps you selected.

If a selected app restarts, spawns new processes or moves to another output device in the middle of recording, Flashback can't be sure it's still removing that app's sound. Rather than risk saving it, Flashback discards the affected stretch of the buffer and refreshes before anything is saved. You won't get that app's audio in a clip you thought was clean.

To remove an app reliably, keep it playing through the Windows default output device.

## Keeping sound in sync

Flashback times desktop and microphone audio against the audio devices' own clocks and lines them up with the video from the first frame. It also corrects clock gaps that some virtual audio cables produce. Replays built from several buffer pieces stay aligned at every join. If a clip ever sounds off, use **Capture health** from the clip's **...** menu in the Library to check its timing and audio alignment. The details are on [[Audio-Video Sync|Audio-Video-Sync]].

## Tips for clean audio

- **Use headphones** if you record your mic. Speakers let game sound leak into the microphone.
- **Avoid "Stereo Mix" or mic mixers as your microphone.** A virtual input that mixes desktop sound into your mic will put desktop sound in the mic track (and in voice command input).
- **Clip sounds aren't recorded.** Flashback's own save sounds change only what you hear, not clip audio.
- **Your voice commands can be heard** in clips if you record your mic, because the clip records everything the mic hears.

## Troubleshooting

| Problem | Try |
|---|---|
| No game sound in clips | Check **Record game and desktop audio** is on and the game plays through the Windows default output. |
| No microphone | Turn on **Include my microphone** and check the **Microphone** choice isn't showing as not connected. |
| Only hear one track in an editor import | Some editors import only the first track by default; look for an option to import all audio streams. |
| Discord still audible | **Add editable audio tracks** must be on, and Discord must use the Windows default output device. |
| Sound drifts or echoes | Run **Capture health** on the clip, and make sure the same sound isn't routed to the mic through a virtual device. |

More audio fixes are on [[Troubleshooting Audio|Troubleshooting-Audio]].

## Related pages

[[Voice Commands|Voice-Commands]] · [[Audio-Video Sync|Audio-Video-Sync]] · [[Editor and Montage|Editor-and-Montage]] · [[Instant Replay|Instant-Replay]]
