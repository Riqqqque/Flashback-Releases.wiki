# Flashback Cloud

Flashback Cloud is the optional, paid add-on that hosts the clips and screenshots you choose, so you can watch them anywhere, keep them to yourself, share them with friends, or send a link that previews in Discord. Everything else in Flashback stays free and works without an account.

> Cloud opens with Flashback 0.8.0. The plans, prices and policies on [flashbk.gg](https://flashbk.gg/cloud) are the live, authoritative versions of what this page summarizes.

## What stays free, and what Cloud adds

| Free, no account needed | With Flashback Cloud |
|---|---|
| Instant replay, screenshots, the Library | Hosted copies of the clips and screenshots you choose |
| Trimming, Discord-sized copies, montages | Per-clip visibility: Only me, Friends, Anyone with the link, or Public on my profile |
| Game folders, per-game profiles, voice commands | Share links at `flashbk.gg/c/...` that preview in Discord |
| Everything stays on your PC | Watching on a phone or any browser at `flashbk.gg/account` |
| | Automatic uploads for games you pick, and the "Flashback upload" voice command |

There is no free Cloud storage. Profiles, friends, the feed and reactions need a Cloud account but **no plan**; uploading needs a plan. See [[Cloud Plans and Billing|Cloud-Plans-and-Billing]].

**"Where offered."** A few options, such as Google sign-in, **Public on my profile**, profiles visible to everyone, custom profile pictures and sharing screenshots with friends, switch on in stages after launch. Until one is available to you, the app and website simply don't offer it. Profiles and friends are available in the United States for now.

## Your original never moves

Uploading makes a **separate hosted copy**. The clip or screenshot on your PC is never replaced, re-encoded or moved, and nothing that happens in Cloud (a cancelled plan, a deleted account, an expired link) touches your local files.

## Nothing uploads unless you choose it

There are exactly three ways a clip leaves your PC through Flashback:

1. You pick a clip or screenshot and choose **Upload to Cloud**.
2. You say **"Flashback upload"** while the voice upload command is turned on.
3. You turn on **Upload new clips automatically** and tick the games whose new clips should upload.

The voice command and automatic uploads are off until you turn them on. New uploads from Flashback 0.8 start as **Only me**, so even an automatic upload stays private until you decide otherwise. Details are on [[Automatic and Voice Uploads|Automatic-and-Voice-Uploads]].

## How an upload works

```
Your clip on disk (never changed)
   |
   |  1. Prepare: only if needed, make a browser-ready H.264/AAC MP4 copy
   |     (low priority; never while a game is in front for automatic uploads)
   v
Temporary share copy on your PC
   |
   |  2. Upload directly to storage with a short-lived permission
   |     (resumes after a dropped connection; checked part by part)
   v
Flashback Cloud
   |
   |  3. Verified, then published with the visibility you chose
   v
Your Cloud clip  ->  Only me / Friends / link / profile
```

- **Prepared only when needed.** If a clip is already browser-ready, it uploads as is. Otherwise Flashback makes an H.264/AAC MP4 copy in one low-priority job that never holds a whole clip in memory.
- **60 FPS hosted copies.** Hosted video is capped at 60 FPS so it plays smoothly in browsers. Your high-frame-rate original stays exactly as recorded.
- **Direct to storage.** Video goes straight from your PC to storage through short-lived upload permissions. It is never relayed through the API server.
- **Resumable and verified.** Larger files go up in parts, and every part is checked. An interrupted upload resumes where it stopped, and the finished file is verified before it is published.
- **Temporary copy cleaned up.** The share copy lives under `%LOCALAPPDATA%\Flashback\Cloud\Cache` and is deleted after the upload, or after a short expiry if the upload never finishes.
- **Screenshots** upload as PNG or JPEG. Flashback first strips text notes, EXIF and XMP data (camera and location details) and timestamps from the uploaded copy. The image itself isn't re-encoded.

## Cloud adds no background weight

Cloud is built so you never pay for it in game performance:

- Cloud code stays asleep until you open the Cloud tab or upload. There is no background polling.
- From 0.8 a small upload queue starts with the app. With nothing queued, it makes no network requests.
- Automatic and voice uploads wait until you stop playing by default. While a game is in front, they are throttled to a rate you choose (4 Mbit/s by default), and a clip that needs converting is never prepared during play.

## Where to go next

| I want to... | Page |
|---|---|
| Compare plans, subscribe, cancel or get a refund | [Cloud Plans and Billing](Cloud-Plans-and-Billing) |
| Decide who can see a clip, share links, Discord previews | [Sharing and Visibility](Sharing-and-Visibility) |
| Upload automatically or by voice | [Automatic and Voice Uploads](Automatic-and-Voice-Uploads) |
| Make a profile, add friends, see the feed | [Profiles and Friends](Profiles-and-Friends) |
| Watch clips on my phone | [Watching on the Web and Phone](Watching-on-the-Web-and-Phone) |
| Export my data, sign out, delete my account | [Cloud Account and Data](Cloud-Account-and-Data) |
| Report a clip or block someone | [Reporting and Safety](Reporting-and-Safety) |

Related pages: [[Privacy]] · [[Security]] · [[Cloud Plans and Billing|Cloud-Plans-and-Billing]] · [[Sharing and Visibility|Sharing-and-Visibility]]
