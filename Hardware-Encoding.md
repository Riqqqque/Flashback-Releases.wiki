# Hardware Encoding

Flashback encodes video on your graphics card's dedicated media engine, not on the CPU and not on the GPU cores your game is using. This page covers which encoders are used where, how the codec is chosen, how NVIDIA, AMD and Intel are handled, and what happens when something can't start.

> **The short version:** the live buffer uses the GPU's own video encoder through Windows Media Foundation, so your CPU and the GPU's 3D engine stay free for the game. **Auto** picks hardware H.264, the most-tested path that plays everywhere. Exports use Flashback's FFmpeg build, which can also use hardware AV1 for smaller files.

## Why a hardware encoder

Modern GPUs have a separate block of silicon for video encoding: **NVENC** on NVIDIA, **AMF/VCN** on AMD, and **Quick Sync** on Intel. It runs alongside the 3D engine, so encoding a 1080p60 stream costs the game far less than a software encoder would. In the published benchmark, Flashback's GPU video-encode load was 7.56% on an RTX 5070 at 1080p60 and 20 Mbps (see [[Benchmarks]]).

Flashback targets a hardware encoder that Windows Media Foundation can use, asks Windows for hardware encoding, and is designed and tested for it. Leaning on a software encoder for the live buffer would quietly take CPU from your game, so that isn't a path Flashback is built or tested around.

## Two places video gets encoded

| Where | Encoder | Codecs |
|---|---|---|
| **Live replay buffer** | The Windows **Media Foundation** hardware encoder, which is backed by your GPU vendor's driver (NVENC, AMF or Quick Sync underneath) | H.264 or HEVC |
| **Exports** (trims, Discord copies, Cloud copies, montages) | Flashback's bundled FFmpeg, calling the vendor encoders directly | H.264, HEVC, AV1 (hardware), with a software H.264 fallback |

The live buffer never calls NVENC, AMF or Quick Sync by name. It asks Media Foundation for a hardware encoder and Windows picks the driver's implementation. Exports go through FFmpeg, which talks to the vendor encoders directly:

| GPU | FFmpeg export encoders |
|---|---|
| NVIDIA | `h264_nvenc`, `hevc_nvenc`, `av1_nvenc` |
| AMD | `h264_amf`, `hevc_amf`, `av1_amf` |
| Intel | `h264_qsv`, `hevc_qsv`, `av1_qsv` |
| Any (Windows) | `h264_mf` (Media Foundation) |
| Fallback | `libopenh264` (software H.264) |

The vendor runtimes load from your installed graphics driver. They aren't shipped with Flashback.

### Why AV1 isn't used for the buffer

The Media Foundation MP4 writer Flashback uses for the live buffer supports H.264 and HEVC only. AV1 is still available for **smaller-file exports**, such as a Discord-sized copy, when FFmpeg confirms a working hardware AV1 encoder on your PC.

## How the codec is chosen

The **Codec** setting has three choices:

| Choice | What it does |
|---|---|
| **Auto · recommended replay path** | Uses hardware **H.264** whenever it's available. If hardware H.264 is unavailable but hardware HEVC encoding *and* local HEVC playback are both verified, uses HEVC. Otherwise H.264. |
| **H.264** | Widest compatibility with Discord, browsers, editors and Windows players. |
| **HEVC** | Better quality per bit, when this PC can both record and play HEVC. |

Auto prefers H.264 because it's Flashback's most-tested replay path and plays everywhere.

### Fallbacks you might see

If you choose HEVC and it can't be used, Flashback switches to H.264 and tells you why:

- *"HEVC hardware recording is unavailable, so Flashback is using H.264."*
- *"Windows cannot play HEVC locally on this PC, so Flashback is using H.264."*
- *"The HEVC encoder could not start with these capture settings, so Flashback switched to H.264."*

A failed HEVC start falls back to H.264 at a clean segment boundary, so the buffer keeps running.

## NVIDIA, AMD and Intel

| | Live buffer rollover path | Notes |
|---|---|---|
| **NVIDIA, H.264** | **Persistent encoder.** One encoder and one Direct3D device epoch stay alive across normal segment rollovers; only the MP4 file output rotates. | The lightest path. All published measurements are on an NVIDIA RTX 5070. |
| **NVIDIA HEVC, AMD, Intel** | **Per-segment compatibility path.** Each segment gets its own encoder instance. | The encoder is recreated off the capture thread at each rollover. |

### AMD notes

AMD graphics run the per-segment path. In 0.8.0, each per-segment encoder on AMD gets its own fresh input textures, instead of reusing textures an earlier, already-destroyed encoder had consumed. This addresses an encoder fault some AMD systems could hit on the second or later segment of a session. If you're on AMD and saw the capture worker restart a few minutes into a session on an earlier version, 0.8.0 is the fix to try first. If the adapter can't be identified, Flashback gives each output its own textures too.

### What's been measured

The test plan calls for NVIDIA, AMD and Intel coverage, but **published measurements and the automated release gate are on NVIDIA** (an RTX 5070). There are no published AMD or Intel figures yet; AMD fixes so far have come from tester reports.

## Encoder settings that matter

- **Constant bitrate at 240 FPS.** High-frame-rate H.264 uses CBR with fixed pacing and low-latency mode to avoid encoder and disk-write bursts.
- **Bounded input.** The encoder reads from a fixed pool of eight GPU-backed samples. Capture never allocates without limit while the encoder is busy.
- **Keyframe-aligned rotation.** At each segment boundary the encoder is asked for a keyframe, and the switch happens on that clean frame, so every segment starts decodable on its own.
- **Profile warnings.** Flashback doesn't promise every GPU can sustain every 4K or high-frame-rate profile. If sustained cadence shows a profile is too demanding, it warns you instead of saving uneven clips.

## Presets and bitrates

| Preset | Output |
|---|---|
| Competitive | 1080p, 60 FPS, 10 Mbps |
| Balanced (default) | 1080p, 60 FPS, 15 Mbps |
| Quality | 1440p, 60 FPS, 21 Mbps |
| High motion | 1080p, 120 FPS, 24 Mbps |

The 4K UHD profile keeps a native 3840×2160 display at native size, reduces larger sources to a 2160-pixel height while keeping the aspect ratio, and never upscales smaller ones. It starts at 45 Mbps, with up to 100 Mbps available. Every resolution, frame-rate and bitrate option is on [[Recording Quality and Presets|Recording-Quality-and-Presets]].

## Exports and priority

Every export encoder runs in a separate FFmpeg process at **below-normal priority**, so a trim or Discord copy finishing in the background doesn't compete with your game. Trims prefer hardware H.264 and fall back to software H.264 if no hardware encoder is usable. See [[FFmpeg build|FFmpeg-Build]].

---

**Related pages:** [[Why Flashback is light|Why-Flashback-Is-Light]] · [[Capture pipeline|Capture-Pipeline]] · [[Recording quality and presets|Recording-Quality-and-Presets]] · [[System requirements|System-Requirements]] · [[Troubleshooting recording|Troubleshooting-Recording]] · [[Benchmarks]]
