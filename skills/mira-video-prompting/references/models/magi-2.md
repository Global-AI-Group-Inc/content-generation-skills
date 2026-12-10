<!-- generated from the registry by comfy_study/comfy_video/build_skills.py; edit the registry, not this file -->

# MAGI-2 (Sand AI) (`magi-2`)

| | |
|---|---|
| seconds | 4-30s, any whole second |
| output | 1080p |
| reference images | 10 |
| audio | yes |
| prompt budget | 6000 chars |
| extend | no |
| draft | no |
| last frame | yes |
| reference clips | up to 5, 30 s each |
| reference audio | up to 5, bound as @AudioN; needs at least one photo or clip alongside |

## When to pick it

MAGI-2 by Sand AI: cinematic long-form takes of 4-30s in one pass, rendered straight in 1080p with native audio and speech, 6 ratios incl. 21:9; up to 10 photo refs, 5 reference clips and 5 audio refs, or a start frame with an optional end frame; no extend and no draft; the cheapest 1080p per second among the long-form models - reach for it for long 1080p takes

## How it reads a prompt

MODEL: MAGI-2 (Sand AI, model id magi-2), 1080p, 4-30 seconds, native synchronised audio with speech, 21:9 / 16:9 / 4:3 / 1:1 / 3:4 / 9:16. A long-form, cinematic model: one coherent take or a multi-shot story of up to 30 seconds in a single pass, rendered straight in 1080p. Sand AI publishes no prompt guide of its own; the request format is the Seedance-compatible one, and our tests of the open MAGI-2 preview showed it follows actions placed on timecodes and renders two-voice dialogue intelligibly. STRUCTURE: (1) a short mapping of every attached asset first - '@Image1 is the woman's appearance, @Image2 is the product, @Video1 gives the camera move'; (2) ONE summary sentence - subject, place, event, style, camera movement; (3) a detailed description - the subject's concrete appearance, the setting, props and background, then the camera: shot size, angle, lens, how steady the framing is; (4) TIMECODED SEGMENTS covering the exact clip length from the CLIP SPEC with no gap and no overrun - '0s-3s: ...' / '3s-8s: ...' or 'Shot 1 (0-3s): ...', roughly one segment per 3-5 seconds, each naming its visuals, camera move, action, dialogue and sound; a 30-second clip tells a real story in eight or nine segments rather than repeating one beat; (5) closing notes of what stays constant - camera behaviour, depth of field, light, ambience, audio bed, mood. DIALOGUE: 'Dialogue (the barista): "we roast it here every morning."' - speaker named, line in double quotes, short enough to land inside its segment, one language per clip. SOUND is written as plain prose inside the segments (ambience, effects, music). Keep every visual instruction positive; end the prompt with 'No subtitles.' so spoken lines are not burned in as captions. Do not write resolution, ratio or duration codes into the text - they are separate parameters. Aim for 200-400 words for a 5-10 second clip and proportionally more for a long one.

## Doctrine

MAGI-2 (Sand AI): a cinematic long-form take or multi-shot story of 4-30 s in ONE pass, straight 1080p, native audio with speech; up to 10 reference photos, 5 clips and 5 audio references, or a start frame with an optional end frame. No extend and no draft. Structure: @Image1-style asset mapping first, a one-sentence summary, a detailed description, timecoded segments '0s-3s: ...' covering the exact duration with no gaps, closing notes of what stays constant, and 'No subtitles.' at the end.

## Format law the critic applies

MAGI-2 format law: whole-second timecodes tiling the duration with no gaps; camera bracket opens each shot; Dialogue (speaker): "line" in double quotes; asset bindings name every @Image/@Video/@Audio once; 'No subtitles.' closes the prompt; no ratio, resolution or duration codes in the text.

## Video references

Attached clips reach MAGI-2 as numbered reference videos after the photos, in upload order: @Video1, @Video2. Bind each one to exactly what it lends - motion and choreography, camera move and pacing, colour grade or the editing rhythm - 'the woman from @Image1 performs the movement of @Video1', 'keep the handheld camera of @Video2' - and name what must not carry over (the people, the place, the product). Clips are 2-30 s each and 30 s in total; a clip cannot be combined with a start or end frame. When a clip is a 3D blockout or playblast (blockout geometry with mannequin, capsule or 3D-model figures in any colours), treat it as a rough guide: bind it to the camera path, the framing and roughly where the characters stand and move, and say that the figures in the clip, whatever they look like, are only stand-ins whose poses and gestures are NOT copied beat for beat - 'the characters do not repeat the movements of the figures in the clip; they look and act as described, in the chosen style, with natural weight and follow-through'. The style comes from the prompt, not from the clip: live action, anime, cartoon or 3D animation alike. Do not ask for 'the framing at each moment' or 'the position of every character', and do not time the actions to the dummies' movements: that makes the model repeat the blockout frame by frame. The blockout's surfaces and simple shapes are placeholders too: flat colours, faceted or noisy surfaces and flat primitive parts become the real materials and forms the prompt describes - say so, and do not claim the blockout has no textures without checking. Copy the figures' motion only when the user wants that exact choreography. The clip is a staging guide (2026-09-15): handled objects and the characters' business with them (the ball, the drink, the phone), gestures, faces, outfits, crowd, plants, props, materials and textures are absent from it on purpose - the prompt writes all of them with their physics (approach, contact, transfer of force, recovery) at real-time speed.
