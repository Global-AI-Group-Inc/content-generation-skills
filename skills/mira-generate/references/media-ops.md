# Clip operations

Tools that take a clip the account already has and return a new generation. Each takes exactly
one source: `sourceGenerationId` for a Mira generation (`list_generations`) or `libraryItemId`
for a file sent through `create_upload` (kind `video`, or `audio` for a track). A source over the
tool's limit is refused (`source_too_long`) before a credit is spent. Every call returns a
generation id; `wait_for_generation` brings the result. Quote with `estimate_cost` and the
source's length in `sourceSeconds`; never from memory.

Sound (voice, music, effects, dubbing, captions, stems, transcripts) is in mira-audio.

`motion_control`, `recast_video`, `lipsync_video` and `avatar_video` also take a `bloggerId`: the
character frame comes from the user's AI Blogger, built from its canon for the clip's ratio, in
place of `characterImageUrl`, and speech defaults to the blogger's pinned voice. The blogger's own
tools (`blogger_motion`, `blogger_speak`) are in ai-blogger.md.

| Tool | Longest source | `estimate_cost` kind |
|---|---|---|
| `modify_video` | 15 s | `modify` |
| `reframe_video` | 15 s | `reframe` |
| `remove_background` | 30 s | `rembg` |
| `motion_control` | 30 s (`orientation: "video"`), 10 s (`"image"`) | `motion_control` |
| `recast_video` | 3 to 10 s | `recast` |
| `lipsync_video` | 60 s | `lipsync` (model `lipsync-2`, `lipsync-2-pro` or `kling`) |
| `avatar_video` | the voice track: 2 to 300 s | `avatar` (model `pro` or `std`, `sourceSeconds` = the audio length) |
| `swap_object` | 10 s (at least 3 s) | `swap` |
| `draw_edit_video` | 4 to 30 s | `draw_edit` (model = resolution `480p`, `720p` or `1080p`, or `seedance-2-6:<resolution>`) |
| `edit_video` | 2 to 45 s | `ai_edit` (`sourceSeconds`, the engine and the resolution) |

## modify_video

The same framing, subjects and motion with one thing changed. `effect` is `lighting`, `weather`,
`time_of_day`, `backdrop` (the environment behind the subjects) or `restyle` (free-form).
`prompt` describes only the change, in English. `strength`: `adhere` keeps closest to the
source, `flex` (default) balances, `reimagine` allows the biggest change. `referenceImageUrl`
optionally shows the target look.

```
modify_video {"sourceGenerationId": "<clip>", "effect": "time_of_day", "prompt": "blue hour after sunset, street lamps on, wet asphalt reflecting them", "strength": "flex"}
```

## reframe_video

A new aspect ratio (`9:16`, `16:9`, `4:3`, `3:4`, `1:1`, `21:9`) with the newly exposed canvas
generated and the subject kept centred: a vertical cut of a landscape clip without letterboxing.
`prompt` optionally says what the filled areas should continue.

```
reframe_video {"sourceGenerationId": "<clip>", "aspectRatio": "9:16", "prompt": "the street continues above and below, same shopfronts"}
```

## remove_background

A clean key without a green screen. The result is the clip on black plus, in `files[]`, a luma
matte MP4 (role `matte`) and, when available, a ProRes 4444 MOV with alpha (role `alpha`).
`subjectPrompt` says what to keep when the frame has several candidates. In After Effects,
`adobe_import_generation` places the matte as the clip's track matte.

```
remove_background {"sourceGenerationId": "<clip>", "subjectPrompt": "the dancer in the red jacket"}
```

## motion_control and recast_video

Two ways to put a new character into a performance:

- `motion_control`: the character in `characterImageUrl` performs the body motion of the clip.
  `orientation: "video"` keeps the clip's framing (up to 30 s), `"image"` the photo's (up to
  10 s). `keepSound` keeps the clip's sound (default true). `prompt` optionally dresses the scene.
- `recast_video`: the person in the clip is swapped for the character in `characterImageUrl`,
  while the performance, the camera, the background and the sound stay; the result is 1080p
  (Kling 3.0 Omni) and `resolution` is ignored.

```
motion_control {"sourceGenerationId": "<dance clip>", "characterImageUrl": "<https image of the character>", "orientation": "video"}
recast_video {"libraryItemId": "<uploaded clip>", "characterImageUrl": "<https image of the character>"}
```

The character image is a Mira image or an upload (`upload_reference_image`), or pass `bloggerId`
for the user's AI Blogger. For a blogger, `blogger_motion` (modes `motion` and `recast`) adds
presets and a spoken line on top (ai-blogger.md). Several people at once, a clip up to 30 s, or a
person together with the place or a product: Miracle (miracle.md). For "this character repeats that motion"
inside a fresh render, `generate_video` with `kling-motion` is the alternative
(mira-video-prompting).

## swap_object

One element of a clip replaced from photos while everything else, the sound included, stays:
`target` is `outfit`, `product`, `location` or `text`; `imageUrls` holds 1 to 4 clean photos of
the new object (uploads or Mira images); `prompt` names what to replace and with what. Any clip
works, with or without a person in it; 3 to 10 s. Longer clips or several objects at once: Miracle
(miracle.md).

```
swap_object {"sourceGenerationId": "<clip>", "target": "product", "imageUrls": ["<https photo of the new bottle>"], "prompt": "replace the energy drink can in her hand with the green glass bottle from the photo, label facing the camera"}
```

## draw_edit_video

`engine`: `seedance-2-5` (default; `480p`, `720p`, `1080p` at 5, 10 and 23 credits per second) or
`seedance-2-6` (`720p`, `1080p`, `4k` at 11, 27 and 44). Take 2.6 when the result must be 4K.

Draw to Edit: the user marks on ONE frame of the clip WHERE to change (circles, arrows,
scribbles, short notes) and says WHAT to change; Seedance changes only that area across
the whole clip and keeps people, motion, camera, timing and the clip's sound. The marks only point
at the area - they never appear in the result. Pass the marked frame as `frameImageUrl`, or the
drawing alone as `overlayImageUrl` (a transparent PNG the size of the frame) and Mira lays it over
the frame at `frameSeconds`; both must be uploaded to Mira first. You cannot draw: ask the user
for the marked frame, or describe the area in words in `prompt` on a clean frame. `prompt` starts
with a verb (replace, remove, add, change); `referenceImageUrl` optionally shows the new look;
`resolution` `480p`, `720p` (default) or `1080p`. Uploaded clips with real people may be refused by
the model (`moderation_blocked`, refunded).

```
draw_edit_video {"sourceGenerationId": "<clip>", "frameSeconds": 2.4, "frameImageUrl": "<https frame with a red circle around the cup>", "prompt": "Replace the paper cup in the circled area with a glass of orange juice"}
```

## edit_video

A prompt-driven edit of the whole clip on HappyWan (Wan 4.0): restyle it, add, remove or replace a
person, an object, the place or the weather, and keep everything the prompt does not name. Nothing
is marked on a frame - the prompt alone says what changes, so name the thing, where it is and what
it becomes. The result has the source's length and aspect ratio; neither can be set. In the prompt
the source is `Video 1`; `referenceImageUrls` (up to 50), `referenceVideoUrls` (up to 9 more clips)
and `referenceAudioUrls` (up to 10) bring the new look, the new object or the new voice, cited as
`Image 1`, `Video 2`, `Audio 1` - every type numbered on its own. `engine` is `happywan`
(default), `happywan-prime` (faster, about 1.4x the price) or `muse-video-2`; `resolution` `480p`, `720p` (default)
or `1080p`; `generateAudio` false drops the sound. `muse-video-2` (Meta) has its own limits: a source of 4-30 s,
720p only, sound always on, up to 20 photos, 4 more clips (all clips together with the source up to 30 s, and
their seconds are paid too) and 5 tracks; take it when faces and performances matter most. The price counts the source seconds AND the
output seconds at the tier's rate, so a 45 s clip pays for 90; quote it first. References must be
the user's own files (uploads or Mira generations). One marked area in an otherwise good take is
Draw to Edit's job; a change of light, weather or time of day alone, up to 15 s, is `modify_video`.

```
edit_video {"sourceGenerationId": "<clip>", "prompt": "In Video 1, replace the red umbrella in the woman's right hand with the yellow umbrella from Image 1; keep her walk, the street and the rain as they are", "referenceImageUrls": ["<https photo of the yellow umbrella>"], "resolution": "720p"}
```

## lipsync_video

The mouth of the speaker in a clip re-animated to a new track: an audio generation
(`audioGenerationId`, from `generate_audio`) or an uploaded track (`audioLibraryItemId`).
`model` `lipsync-2` (default), `lipsync-2-pro` for close-ups, or `kling` - the cheapest, which
lays the track once from the start and trims to the shorter of the two, so it takes only
`syncMode` `cut_off`. `syncMode` when the lengths differ: `cut_off` (default), `loop`, `bounce`,
`silence`, `remap`. Writing the speech and the voice is in mira-audio.

## avatar_video

Kling AI Avatar - talking portrait (works with a `bloggerId` too). The name is the model's: it is
not the user's character, which is an AI Blogger. A still portrait that speaks or sings a voice
track (Kling AI Avatar v2): lips, face, head and shoulders move with the audio, and the clip is
exactly as long as the track. Needs no clip at all - the source is the AUDIO:
`audioGenerationId` (a `generate_audio` kind `speech` result) or `audioLibraryItemId` (a track
from `create_upload` kind `audio`), 2 to 300 s, plus `characterImageUrl` with one clearly visible
face, front or three-quarter, or a `bloggerId`. `mode` `pro` (default, sharper) or `std` (half
the price); `prompt` optionally steers expression and mood. The price runs per second of audio,
so a long track adds up: quote `estimate_cost {"kind": "avatar", "model": "pro", "sourceSeconds":
<audio length>}` first. Only animate people the user has the right to animate.

```
avatar_video {"characterImageUrl": "<https portrait>", "audioGenerationId": "<speech generation>", "mode": "pro"}
```

When a clip of the person already exists and only the words change, `lipsync_video` is the
cheaper road. For the user's AI Blogger, `blogger_speak` runs the whole chain in one call: the
script, the blogger's voice and the portrait (ai-blogger.md).

## list_effects

Ready-made presets where the prompt is already written and the user brings a photo or a clip:
cakeify, figurine, age progression, weather change, explosion and more. Pass the id as `effect`
on `generate_image` or `generate_video`; your own `prompt` becomes a short refinement appended
to the effect's text, and the effect picks its model unless you name one. `needs` says what to
attach; `options` are set through `effectOptions`. An effect is not a style and not a playbook:
use one only when the user asks for that named effect.

## marketing_brief

A plan for a short product clip, returned in the same call: a script, a shot list, a ready
English prompt for `generate_video` (references cited as `@Image1`...), a caption, hashtags and
voiceover text. `format` is `showcase`, `review`, `unboxing` or `how_to`; describe the product
with `productUrl` and/or `productName` and `productDescription`; `referenceImageUrls` (up to 4)
become the visual references; `durationSeconds` 5 to 15; `language` for the script and caption
(the prompt is always English); `platform` as a hint. Then run `generate_video` with the prompt
and the same references, and voice the text with `voiceover_video` on the finished clip
(mira-audio). Priced with `estimate_cost` kind `marketing`.

## Image operations (Nano Banana 3)

Four tools over a finished IMAGE - a Mira image (`sourceGenerationId`, `imageIndex` when the
generation has several) or an upload (`libraryItemId`, `create_upload` kind `image`). Each returns
a new generation; the original stays. Quote with `estimate_cost` kind `image_op`, model = the
operation.

| Tool | Price | What comes back |
|---|---|---|
| `upscale_image` | `target` `2k` 5, `4k` 10 (default), `8k` 28 | The same picture with real detail at that size. 8K needs a source of at least 2K: upscale to 4K first. |
| `cutout_image` | 8 | The subject (or what `subject` names) in place on a transparent canvas, an RGBA PNG; glass, smoke and hair stay partly see-through. For a VIDEO matte use `remove_background`. |
| `split_image_layers` with `engine: "nano-banana-3"` | 5 per layer, 30 reserved | 3-6 full-canvas layers the size of the source: the background with the elements removed and filled in, then each element alone on transparency. `prompt` may name the elements. Unused reserve is returned. |
| `edit_image_area` | 5 | Only the area painted WHITE in a mask PNG changes; everything else stays pixel for pixel. |

```text
edit_image_area {"sourceGenerationId": "<image>", "maskUrl": "<uploaded PNG>", "prompt": "Replace the paper straw with a fresh sprig of mint"}
```

The mask is a PNG the size of the source - white where to change, black elsewhere - uploaded with
`upload_reference_image` or `create_upload` first; its URL goes in `maskUrl`. The prompt starts
with a verb and says only what goes into the area. When nothing is masked, change the picture with
`generate_image` and the image as a reference instead.
