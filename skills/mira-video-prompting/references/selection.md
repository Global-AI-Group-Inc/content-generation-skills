<!-- generated from the registry by comfy_study/comfy_video/build_skills.py; edit the registry, not this file -->

# Selecting the model

Facts per model, straight from the registry. The routing rule is in SKILL.md; this is the
table it points at.

| key | model | seconds | output | references | audio | prompt budget |
|---|---|---|---|---|---|---|
| `seedance-2-6` | ByteDance Seedance 2.6 | 4-30s, any whole second | 720p by default; 1080p with quality=hd; 4K with quality=uhd | up to 30 native | yes | 6000 |
| `seedance-2-5` | ByteDance Seedance 2.5 | 4-30s, any whole second | 720p; 1080p with quality=hd; 480p draft, finalized to 1080p | up to 30 native | yes | 6000 |
| `magi-2` | MAGI-2 (Sand AI) | 4-30s, any whole second | 1080p | up to 10 native | yes | 6000 |
| `runway` | Runway Gen-4.5 | 5 / 10 | provider default | up to 4, merged into one start frame | no | 1000 |
| `kling` | Kling 3.0 | 3-15s, any whole second | 1080p by default; 720p with quality=sd; 4K with quality=uhd | up to 7 native | yes | 2500 |
| `kling-4` | Kling 4.0 | 3-30s, any whole second | 720p by default; 1080p with quality=hd | up to 7 native | yes | 5000 |
| `kling-4-5` | Kling 4.5 Preview | 3-45s, any whole second | 1080p; 480p draft, finalized to 1080p | up to 1 native | yes | 7000 |
| `kling-turbo` | Kling 3.0 Turbo | 3-15s, any whole second | 1080p by default; 720p with quality=sd | up to 1 native | yes | 2500 |
| `kling-motion` | kling-motion | 5 / 10 / 15 / 30 | 1080p by default; 720p with quality=sd | up to 1 native | yes | 2500 |
| `omni` | Google Gemini Omni 1.2 Flash | 3-15s, any whole second (3-10s with a first and a last frame) | 720p by default; 360p with quality=sd; 1080p with quality=hd; 4K with quality=uhd | up to 6 native | yes | 3000 |
| `minimax` | MiniMax H3 (Hailuo 3.0) | 4-15s, any whole second | 1080p by default; 720p with quality=sd | up to 9 native | yes | 6400 |
| `happyhorse` | HappyHorse 1.1 | 5 / 10 / 15 | 1080p by default; 720p with quality=sd | up to 1 native | yes | 400 |
| `wan3` | Wan 3.0 | 2-30s, any whole second | 1080p by default; 480p with quality=ld; 720p with quality=sd | up to 10 native | yes | 8000 |
| `wan3-prime` | Wan 3.0 Prime | 2-30s, any whole second | 1080p by default; 480p with quality=ld; 720p with quality=sd | up to 10 native | yes | 8000 |
| `happywan` | HappyWan | 2-45s, any whole second, or auto (the model picks the length) | 720p by default; 480p with quality=ld; 1080p with quality=hd | up to 50 native | yes | 10000 |
| `happywan-prime` | HappyWan Prime | 2-45s, any whole second, or auto (the model picks the length) | 720p by default; 480p with quality=ld; 1080p with quality=hd | up to 50 native | yes | 10000 |
| `muse-video-2` | Meta Muse Video 2 | 4-30s, any whole second | 720p | up to 20 native | yes | 6000 |

## What each model is for

- **`seedance-2-6`** — the Seedance with 4K: up to 30s in one pass at 720p, 1080p or 4K, native audio in 11 languages, 30 photo / 10 clip / 10 audio refs (audio alone works too), start and end frame, extends both ways, edits clips, MOV master; a bit pricier than seedance-2-5 (45 vs 41 credits per 5 s) and has no 480p draft - take it when the clip needs 4K or the newest Seedance, and seedance-2-5 when a cheap draft matters. Seconds of input clips are billed too
- **`seedance-2-5`** — the long-form specialist: up to 30s, heavy referencing (storyboards, keyframe chains, video edit/extend); ~1.6x the price of seedance and pricier than kling-4 or wan3, which also reach 30s - reach for it when length or reference volume decides the clip. ALSO the camera-trick model WITH audio: in live runs (2026-09-06) it executed every phased single-take trick as written - a top-down crash dive, a full 360 orbit returning to the start, a whip pan fusing two locations, a dolly zoom, a camera struck and falling while it records, a locked day-night cycle, a pass through a mirror into a new place - where Runway smeared or split half of them and Kling stopped short of the move; when the MOVE is the concept and the clip needs sound, this is the key
- **`magi-2`** — MAGI-2 by Sand AI: cinematic long-form takes of 4-30s in one pass, rendered straight in 1080p with native audio and speech, 6 ratios incl. 21:9; up to 10 photo refs, 5 reference clips and 5 audio refs, or a start frame with an optional end frame; no extend and no draft; the cheapest 1080p per second among the long-form models - reach for it for long 1080p takes
- **`runway`** — Gen-4.5, text-to-video AND image-to-video: the sequencing specialist - executes several ordered camera moves and timed beats inside ONE prompt, and takes forceful camera work (sweeping arcs, crash zooms, whip pans) the others smear; weak on fine motor detail; NO audio; 720p; 5/10s
- **`kling`** — best human anatomy and physics (sport, cloth, water), legible in-frame text, native audio with multi-speaker dialogue and accents; 3-15s; 1080p output
- **`kling-4`** — Kling 4.0: ONE continuous take of 3-30s, 720p by default and 1080p with quality=hd, native audio always on, 21:9 available; best-in-line anatomy, physics and legible in-frame text; up to 7 photo refs or one reference clip, start and end frames; slightly cheaper than kling; no multi-shot and no 4K - for those use kling
- **`kling-4-5`** — Kling 4.5 Preview, the newest Kling: 3-45s in ONE pass, multi-shot by timecodes, 1080p, native audio always on with lip-synced dialogue in any language, fast real-world motion and handheld camerawork; 21:9 / 16:9 / 4:3 / 1:1 / 3:4 / 9:16; start frame, end frame or both; a cheap 480p draft that finalize_draft turns into 1080p of the same take; NO reference photos or clips (use kling-4) and no 4K (use kling)
- **`kling-turbo`** — the faster, cheaper Kling 3.0: ONE continuous take from text or a single start frame, native audio always on; 3-15s; 1080p; no reference photos, clips, end frames or multi-shot - for those use kling
- **`kling-motion`** — motion transfer: ONE photo of a character + ONE driving video (3-30 s, one person, single take) - the character in the photo performs the motion of the video; output length = video length; 1080p; keeps the clip's original sound. The only model that copies choreography exactly. Needs both inputs - refuse without a video
- **`omni`** — self-directing storyteller and the only model that can EDIT an existing clip: multi-shots by default, renders on-frame text well, 3-15s at the length you pass (any whole second; 3-10s with a first and a last frame); 720p, plus a cheap 360p tier for quick tries and 1080p / 4K tiers; up to 6 photo refs and first/last frame anchors, but NO clip input at all - its video port is closed on our key
- **`minimax`** — the purpose model for SPEECH plus legible/Cyrillic in-frame text - the only one holding both; millisecond-precise shot timing; 4-15s; NOT a general default
- **`happyhorse`** — dialogue-first with 7-language lip-sync; single-beat clips and exotic vertical ratios; briefs must stay tiny; ONE photo only - the nine-reference route exists but is not paid on our key
- **`wan3`** — the long-take model: 30 seconds in ONE continuous generation, so a whole story keeps one look and one cast - no stitching; shot-numbered storyboard with timecodes, native audio, 10 photo refs; 2-30s; 1080p
- **`wan3-prime`** — the accelerated Wan 3.0: the same long take (30 seconds in ONE generation, one look and one cast), the same shot-numbered storyboard, native audio and 10 photo refs, rendered several times faster; ~1.4x the price of wan3; 2-30s; 1080p
- **`happywan`** — Alibaba Wan 4.0: the longest take in the line-up - 2-45s in ONE generation (or auto length), one look and one cast, shot-numbered storyboard; 720p by default with 480p and 1080p tiers; native audio, switchable; the heaviest referencing - up to 50 photo refs, 10 reference clips and 10 audio refs (a voice or a score to follow); first and last frames; extends forward, backward or at both ends; reach for it past 30s or when a whole cast or product set must appear in one clip
- **`happywan-prime`** — the faster HappyWan: the same Wan 4.0 long take (2-45s or auto length, 50 photo / 10 clip / 10 audio refs, first and last frames, extend in any direction, switchable native audio), rendered faster at ~1.4x the price of happywan; 720p by default with 480p and 1080p tiers
- **`muse-video-2`** — Meta Muse Video 2: one continuous take of 4-30s at 720p with native sound always on - quoted dialogue with lip sync, effects and music; believable people and emotional performances, phone-shot and handheld looks; 9:16 / 16:9 / 1:1 / 4:3 / 3:4 / 21:9; an opening frame, or up to 20 photo refs and 5 audio refs (a voice or a score) as @Image1 / @Audio1; extends forward; edits clips via AI Edit; NO end frame, no reference clips and no 1080p

Withdrawn from the lineup (still in the registry for old jobs and pricing): `capricornus-1`, `veo`, `veo-lite`, `veo-quality`, `seedance`, `wan`, `grok`. Do not pick them.

The registry default is `omni`. An empty or unknown model id resolves to it silently.
