# Editor and Montage

Flashback has a built-in editor for the jobs you actually do with game clips: cut a clip down to the good part, make a copy small enough for Discord, and stitch several clips into one montage. Your originals are never changed. This page covers the Editor tab end to end.

![The Editor: a clip preview, the storyboard timeline with trim handles, Save trimmed copy and the Discord copy panel](images/app-editor.png)

*The Editor, shown on Flashback 0.7.41.*

## Open a clip in the Editor

There are three ways in:

- In the **Library**, click **Edit clip** on any video.
- Open the **Editor** tab and click **Choose video**.
- Drag a video onto the Editor. It accepts **MP4, M4V, MOV, MKV and WebM**, so you can trim files that didn't come from Flashback too.

To swap to a different video, use **Replace video**.

The Editor only does work while you're using it. It builds the storyboard (the strip of frames along the timeline) once when you open a clip, holds it in memory, and closes its preview player when you leave the Editor or minimize Flashback. Nothing about editing runs in the background while you play.

## Trim a clip

1. Drag the two handles on the **TIMELINE** to choose exactly what stays.
2. Fine-tune under **Trim points**: the **START** and **END** buttons move each point by 0.1 seconds. **Reset selection** goes back to the whole clip.
3. Click **Preview selection** to play just that part. Playback stops at the end point.
4. Click **Save trimmed copy**.

The copy is saved next to the original as `<clip name> - Trimmed.mp4`, with a number added if that name is taken. (If the original is outside your clip folder, the copy goes to your clip folder instead.) To save somewhere else, use **Choose destination...** instead. When it's done, **Show saved clip** opens it in File Explorer.

### Keyboard on the timeline

| Key | Does |
|---|---|
| Up / Down | Choose the start handle, end handle or preview position |
| Left / Right | Move the chosen one |
| Shift + Left / Right | Move it in one-second steps |

### Watch fullscreen

**Watch clip in fullscreen** opens the clip in a fullscreen player on the same display. **Space** plays and pauses, **Left** and **Right** jump 5 seconds, **Home** and **End** go to the start and end, and **Esc** or a double-click closes it.

### What a trim does to the file

- Your original is never modified. A trim always makes a new file.
- The copy is written to a temporary file first and only moved into place when it's complete, so you never end up with a half-written clip in your library.
- Trims are re-encoded for frame-exact cut points, using your GPU's hardware H.264 encoder when it's available and a software encoder otherwise.
- The trimmed copy is capped to a bitrate based on the source, so trimming doesn't make a clip larger than it needs to be.
- Exports run at below-normal priority so they don't compete with a game you've gone back to.

### Input overlay on export

If the clip was saved with the [[input overlay|Overlays]] on, the **INPUT OVERLAY** section lets you choose whether this copy includes it. Turn **Include input overlay in exported copy** off to export clean video. The original clip stays clean either way, so you can make one copy with the overlay and another without.

## Make a Discord-ready copy

Discord caps upload sizes, and a 1440p clip rarely fits. The **DISCORD COPY** section makes a separate MP4 that does.

1. Pick the **UPLOAD LIMIT** that matches your account:

   | Target | Limit |
   |---|---|
   | Discord Free | 10 MB |
   | Nitro Basic | 50 MB |
   | Discord Nitro | 500 MB |

2. Pick a **VIDEO FORMAT**:
   - **H.264 compatibility**: best playback support across Discord and Windows.
   - **Smaller file**: uses hardware AV1 or HEVC when your GPU and Flashback's FFmpeg confirm a working encoder, and falls back safely when they don't.
3. Click **Make Discord copy**, or **Choose destination...** to pick where it goes.

The copy is named `<clip name> - Discord 10 MB.mp4` (or 50 MB / 500 MB) and saved next to the original. It uses your trim selection, so trim first if you only want part of the clip.

If the clip already fits and nothing needs changing, Flashback copies it at original quality instead of re-encoding. If the first encode comes out over the limit, Flashback encodes it again at a smaller size. The **Compress for Discord** item in the Library's **...** menu does the same job in one step.

Want a link instead of a file? Upload the clip to Flashback Cloud and share the link; it previews in Discord. See [[Sharing and Visibility|Sharing-and-Visibility]].

## Montages

A montage joins several clips into one MP4, in the order you choose, with each clip trimmed the way you want. It's made entirely on your PC.

### Start a montage

- In the **Library**, click **Select**, pick at least two videos and click **Make montage**. They open in montage mode in the Library's current order. Screenshots are left out with a note.
- Or in the Editor, choose montage mode and use **Add clips**, or drag videos in. **Add** adds more videos from your PC later.

### Build it

| Step | How |
|---|---|
| Order | Drag clips in **MONTAGE CLIPS**, or use **Move up** and **Move down**. Clips play in list order. |
| Trim each clip | Select a clip, then drag the handles under **CLIP TRIM**. **IN** and **OUT** move by 0.1 seconds; **Reset trim** uses the whole clip. The same timeline keys as the trim editor work here. |
| Preview | **Preview clip** plays the selected clip's trimmed part. |
| Remove | **Remove from montage** on one clip, or **Clear montage** for all of them. |

### Limits and options

| Option | Choices |
|---|---|
| Clips | 2 to 20 videos |
| Total length | Up to 30 minutes |
| **OUTPUT SIZE** | **1080p** (default), **720p**, or **Match first clip** (keeps the first clip's size, up to 2560×1440) |
| **FRAME RATE** | **60 FPS** (default) or **30 FPS** |

### Export

Click **Export montage**. Progress shows as it goes, and **Cancel export** stops it cleanly.

- The montage is saved as `Montage <date> <time>.mp4`, for example `Montage 2026-10-03 21-30-12.mp4`, and appears in your Library. If every clip is from the same game, it goes into that game's folder. Otherwise it goes into a **Montages** folder inside your clip folder.
- It's written as a partial file and moved into place only when finished.
- It runs at below-normal priority with Flashback's bundled FFmpeg. Nothing goes to the cloud.
- It keeps running if you close the window.
- While it runs, the source clips are protected from automatic storage cleanup, so the storage limit can't remove a clip the montage still needs.

When it's done, **Show montage** opens it in File Explorer. **Upload to Cloud** lets you name it and upload a copy like any other clip; that's a separate step you choose. Automatic uploads only pick up new replays, so a montage is never uploaded unless you upload it.

## Closing Flashback during an export

- Closing the window during a trim, Discord copy or montage lets it finish in the tray.
- Choosing **Quit** while an export or upload is running asks you first, so you don't lose it by accident.

## Related pages

[[Library]] · [[Overlays]] · [[Sharing and Visibility|Sharing-and-Visibility]] · [[Instant Replay|Instant-Replay]]
