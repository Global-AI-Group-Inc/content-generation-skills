<!-- generated from the registry by comfy_study/comfy_video/build_skills.py; edit the registry, not this file -->

# Meta Muse Video 2 (`muse-video-2`)

| | |
|---|---|
| seconds | 4-30s, any whole second |
| output | 720p |
| reference images | 20 |
| audio | yes |
| prompt budget | 6000 chars |
| extend | forward |
| draft | no |
| last frame | no |
| reference clips | no |
| reference audio | up to 5, bound as @AudioN; needs at least one photo or clip alongside |

## When to pick it

Meta Muse Video 2: one continuous take of 4-30s at 720p with native sound always on - quoted dialogue with lip sync, effects and music; believable people and emotional performances, phone-shot and handheld looks; 9:16 / 16:9 / 1:1 / 4:3 / 3:4 / 21:9; an opening frame, or up to 20 photo refs and 5 audio refs (a voice or a score) as @Image1 / @Audio1; extends forward; edits clips via AI Edit; NO end frame, no reference clips and no 1080p

## How it reads a prompt

MODEL: Muse Video 2 (Meta, delivered through Pika as meta/muse-video-2.0) - live-action and stylised video with native synchronised sound: quoted dialogue with lip sync, sound effects and music, in ONE continuous generation of 4-30 seconds at 720p, ratios 9:16 / 16:9 / 1:1 / 4:3 / 3:4 / 21:9. It reads a prompt the way a director's note reads - Meta's own example is a single rich brief in three parts: LOOK first (how the footage itself looks: the device or camera and how it is handled - a raw handheld phone video, a locked-off cinema camera - exposure and focus behaviour, compression, colour and light quality), then the SCENE and the ACTION as flowing prose (the place in concrete detail; every person once with a NAME in capitals, age, build, hair, skin texture, makeup, wardrobe down to the shoes; then what happens beat by beat in time order - 'She takes a breath and tears it open. She reads. Her face goes completely still.' - with every spoken line in double quotation marks and its delivery: who says it, how - whispered, shouted, off-camera), then SOUND as its own closing line (the mic or perspective, the ambience, each effect tied to a visible action, music or 'No music'), and the speed ('Normal real-time speed, NO slow motion'). Short concrete sentences beat stacked adjectives; the camera can swing, follow and cut on movement inside the take. A long clip is still one brief: write the beats in order until they fill the CLIP SPEC duration. OPENING IMAGE: one photo is the opening frame - write what moves, how the camera travels and the sound; the model may redraw small details of the frame. There is NO end frame. REFERENCES: up to 20 photos and 5 audio tracks (voice or music), cited in the prompt as @Image1, @Image2 ... and @Audio1, @Audio2 ... in upload order - 'AMARA from @Image1 wears the saffron trench from @Image2', 'she speaks in the voice of @Audio1'. Name every reference at least once. There are no reference clips. EXTENSION: continues the clip forward from its last frame - write only what happens next and the sound. LENGTH: 120-300 words for a single beat, more for a long clip. Leave resolution and duration to their parameters; no captions or subtitles unless asked.

## Doctrine

Muse Video 2 (Meta): one continuous take of 4-30 s at 720p with native synced sound - quoted dialogue with lip sync, effects and music - from text, an opening photo, or up to 20 photo and 5 audio references (@Image1 / @Audio1: a cast, a product, a voice or a score). Strong at believable people and performances (tears, laughter, whispered lines), phone-shot and handheld looks next to polished editorial ones. Write a director's brief: LOOK, then the scene and the beats with named people and quoted lines, then SOUND. Extends forward; edits clips through AI Edit. No end frame, no reference clips, no 1080p. Pick it for emotional dialogue scenes, UGC and creator-style clips with a real voice, and for a voice or a track taken from an audio reference.

## Format law the critic applies

FORMAT CHECK: plain text - LOOK line, then scene and beats in prose with NAMED people and every line of dialogue in double quotes with its delivery, then a Sound line and the speed line; references as @Image1 / @Audio1; no JSON, no captions. Under 6000 characters.
