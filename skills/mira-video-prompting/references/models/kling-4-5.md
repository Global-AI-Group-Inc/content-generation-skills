<!-- generated from the registry by comfy_study/comfy_video/build_skills.py; edit the registry, not this file -->

# Kling 4.5 Preview (`kling-4-5`)

| | |
|---|---|
| seconds | 3-45s, any whole second |
| output | 1080p; 480p draft, finalized to 1080p |
| reference images | 1 |
| audio | yes |
| prompt budget | 7000 chars |
| extend | no |
| draft | yes: generate_video draft=true renders 480p; finalize_draft re-renders the same take in 1080p within 14 days |
| last frame | yes |
| reference clips | no |
| reference audio | no |

## When to pick it

Kling 4.5 Preview, the newest Kling: 3-45s in ONE pass, multi-shot by timecodes, 1080p, native audio always on with lip-synced dialogue in any language, fast real-world motion and handheld camerawork; 21:9 / 16:9 / 4:3 / 1:1 / 3:4 / 9:16; start frame, end frame or both; a cheap 480p draft that finalize_draft turns into 1080p of the same take; NO reference photos or clips (use kling-4) and no 4K (use kling)

## How it reads a prompt

MODEL: Kling 4.5 Preview (Kuaishou) - the newest Kling: photoreal live action with clean anatomy, physically believable fast motion, real handheld camerawork and native synced sound with lip-synced dialogue in any language, in clips of 3-45 s at 1080p (a 480p draft can be finalized to 1080p). Text-to-video (21:9, 16:9, 4:3, 1:1, 3:4 or 9:16) or image-to-video from a start frame, an end frame or both. No reference photos and no reference clips: everything the clip needs is in the words or in the frames. Write it the way Kling's own 4.5 example does - plain labelled blocks: the OPENING FRAME (the place, the subject, the look, the light); CAST (every person once, with a name, age, build and outfit); then the shots on a timeline that tiles the whole clip - '[Shot 1, 0-6s] ...', '[Shot 2, 6-12s] ...' - each shot one action bound to a named person, cause before effect, every spoken line in quotes with the speaker and the language ('the coach says in English: "Again."'); SOUND: the ambience and the effects tied to visible actions; CAMERA: the operator and the move (handheld, whip pans, rack focus - or a locked tripod); LOOK: colour, light, contrast and grain in plain words, real-time speed ('no slow motion'), and continuity ('every character keeps the same face and outfit in every shot; anyone who enters walks in from the frame edge'). A single take is fine too - then write one shot with one camera move. With a start frame, write only what moves and how the camera moves - the frame already fixes the subject, the scene and the style. No narrator and no subtitles unless asked. Scale the timeline to the clip length in the CLIP SPEC. Full prompt under 7000 characters.

## Doctrine

Kling 4.5 Preview: the newest Kling - photoreal live action, fast real-world motion, handheld camerawork and native synced sound with lip-synced dialogue in any language; 3-45 s in ONE pass, multi-shot by timecodes ([Shot 1, 0-6s] ...), 1080p, 21:9 / 16:9 / 4:3 / 1:1 / 3:4 / 9:16. A start frame, an end frame or both; NO reference photos or clips. A cheap 480p draft (quality=draft) can be finalized to 1080p of the same take within 14 days. Pick it for long single-pass stories with dialogue (up to 45 s) and for drafting cheaply before paying for 1080p. Pick kling-4 for reference photos (@image_N) or a reference clip, kling for 4K.

## Format law the critic applies

FORMAT CHECK: plain text in labelled blocks (OPENING FRAME, CAST, [Shot N, a-bs] lines, SOUND, CAMERA, LOOK), timecodes inside the clip duration, every line of dialogue with speaker and language, no @image tags and no JSON. Under 7000 characters.
