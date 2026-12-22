# References, locks and failure handling

## Brand assets

`list_brand_assets` returns three kinds of asset with ids:

- **AI Blogger**: the user's recurring character - a person (`kind: human`) or a designed
  character or anthropomorphic animal (`kind: mascot`, which keeps its own render style in every
  scene). Pass `bloggerId` (`avatarId` is the older name of the same parameter and still works).
  The platform injects the canonical shots and an appearance passport (CHARACTER LOCK). Identity
  never changes: face, hair, build, age, marks. Clothes, and the medium of a photoreal person, may
  change; say so in the prompt when they should. A user with none can build one right here:
  `create_blogger_draft` from traits or words, then `save_blogger` (ai-blogger.md); the AI Bloggers
  section of the Mira app does the same. The character sheet (the 2×3 collage) is a showcase only: the
  platform sends the separate canonical angles each video model is tuned for (a face close-up, a
  portrait, full body, three-quarter, profile). Never pass the sheet as a reference URL, a grid in
  the input turns into a split frame.
- **location** (`studioId`): a place. The platform injects its reference and a scene passport
  (SCENE LOCK). Keep its signage and lettering in frame; they are the user's own, not third-party
  brands.
- **product** (`productId`): the thing being sold. Its photos become references, its name and
  description become facts (PRODUCT LOCK). The product stays the hero and keeps shape, colours and
  label. Packaging may appear beside it, never over it.

Pass the id and describe the asset consistently. Do not paste the passport text into the prompt;
the platform already did.

## Reference URLs

`referenceImageUrls` takes up to eight public HTTPS URLs on most models; `happywan` and
`happywan-prime` take up to fifty, beside ten clips and ten audio tracks - seventy references in
one call (`list_models` `max_images`). One image on a video call turns it
into image-to-video with that frame as the start. Several images are merged into one start frame
on most models; `seedance-2-5` takes them natively and is the only family where an attached
AI Blogger or photo of a person reaches the model as an identity rather than a rebuilt frame.
Seedance screens every photo for real-looking faces before billing. When it refuses one, the
platform registers the refused photos in its private asset library for the length of that one
render, sends the same take again with them as assets, and deletes them as soon as the render
ends - the face stays the one in the photo, and nothing is needed from you: the call simply
takes a little longer. Only AI Blogger, uploaded and library photos go this way; a
stylised request (`style` anime, render3d or pixel, or a drawn medium in the prompt) is redrawn
into one composed start frame instead, because an asset would drag the clip back to photoreal.
Private and loopback addresses are refused.

An image attached to a chat is not a URL. If the client has file access, read the file and call
`upload_reference_image` with its bytes; if it does not, ask the user for a link.

## Keyframe anchors

`startImageUrl` and `endImageUrl` on `generate_video` are the clip's literal FIRST frame and the
frame it must land on. This is how shots chain without a visible seam: the end frame of one shot
becomes the start frame of the next.

They are a SEPARATE MODE at the provider, not two more references. With a pair attached you may
not pass `referenceImageUrls`, `referenceVideoUrls`, `referenceAudioUrls`, `imageRole`,
`bloggerId`, `studioId` or `productId` in the same call - ModelArk answers *"first/last frame
content cannot be mixed with reference media content"*, and the platform refuses the call before
a single credit is spent rather than letting you pay for a request the provider will reject. Make
two calls when you need both: one to build the frame, one to animate it.

A target end frame is accepted by `seedance-2-5`, `seedance-2-6`, `kling`, `minimax`, `omni`, `happywan`,
`happywan-prime` and the whole Veo family; `list_models` reports `supports_last_frame` per model,
and everything else refuses with `end_frame_not_supported`. On most of them `endImageUrl` needs
`startImageUrl` alongside it - a clip cannot land on a frame without starting from one. `minimax`,
`happywan` and `happywan-prime` are the exceptions: they take an end frame ALONE, and the clip then
starts wherever the model likes and simply has to land there.
`list_models` flags that as `supports_last_frame_only`.

Each family carries the anchors differently, which matters only when something goes wrong:
`seedance-2-5`, `seedance-2-6` and `wan3` send them as separate content roles, `happywan` as first- and last-frame
fields, Veo as a `lastFrame` field, and
`omni` as plain words inside the prompt ("start exactly on photo 1 and land exactly on the last
photo") - Omni 1.2 deprecated its control tags. On `omni` a first-and-last-frame clip runs 3-10 s.

The end frame is a strong directional guide, not a pixel-perfect constraint: the clip moves
towards it and the final rendered frame may differ slightly. Build the second frame by EDITING
the first (`generate_image` on it) rather than writing a fresh prompt, or the model spends the
shot reconciling two different rooms.

## Video references

`referenceVideoUrls` on `generate_video` takes public HTTPS clips (mp4/mov, up to
200 MB each). The model borrows their motion, camera work, pacing or grade - never the people,
the place or the product in them. Only `seedance-2-5`, `seedance-2-6`, `seedance`, `minimax`, `wan3`, `wan3-prime`, `wan`,
`happywan`, `happywan-prime`, `kling` (one clip, 3-10 s, Kling 3.0 Omni: `@video_1`, native audio
off) accept clips; `omni` does NOT - its video port is closed on our key;
every other model refuses with `video_not_supported`. How many and how long differs per model -
`seedance-2-5` and `seedance-2-6` take ten, 30 s in all, `wan3` five of 15 s, `happywan` ten of 2-45 s with 45 s in
all, `kling` one of 3-10 s - so read
`max_videos`, `video_ref_max_seconds`, `video_ref_min_seconds` and
`video_ref_max_seconds` from `list_models` instead of assuming three. Bind each clip in the prompt the way the model's file says: `@Video1`
on Seedance, `Video 1` on Wan and HappyWan, `reference video 1` on MiniMax, `<VIDEO_REF_0>` on
Omni - an unbound clip is ignored. A clip this account generated earlier (`list_generations`) is a valid
URL, which makes "do it again with this motion" a one-call job.

On `seedance-2-5` and `seedance-2-6` the seconds of the clips are paid: the price is (clip seconds +
output seconds) at the tier's rate whenever that is more than the plain price. Quote it with
`estimate_cost` and `videoRefSeconds` = the total length of the clips.

Seedance (ModelArk) screens reference clips the way it screens photos: a clip that shows a
real-looking person who is not one of the account's AI Bloggers is refused before billing
(`moderation_blocked`). Blockout playblasts, capsule or mannequin figures, stylised characters and
the account's own AI Bloggers pass. For a real stranger's motion take `minimax`, `wan3` (or
`wan3-prime`), `omni` or `kling-motion`. Give every reference ONE narrow job with an explicit
rejection, the way the providers' own guides put it: "@Image1 controls only the product's shape,
materials and label - do not copy its background, lighting or angle"; "@Video1 sets only the camera
path, the framing and the cuts - do not copy its figures, surfaces or colours". An image and a
video never do the same job.

`imageRole` on `generate_video` says what a SINGLE photo is for: `reference` - it shows the hero, the
place or the product and the model builds its own first frame (`seedance-2-5`, `seedance-2-6`, `seedance`, `veo*`,
`minimax`, `wan*`, `happywan*`, `omni`, `kling`, `muse-video-2`); `start_frame` - the photo is the literal opening
frame the clip grows out of; `auto` (default) - a reference on every model that has the mode, a
start frame on `runway`,
`happyhorse`, `grok`. So when the user wants THIS photo animated (a product shot coming alive, a
live cover), pass `start_frame` explicitly. Two or
more photos are always references. Say which one you mean: a product shot you want animated is a start
frame; a photo of a place you want the clip to be set in is a reference.

`kling-motion` is the exception: it REQUIRES exactly one clip of a person performing the motion
(3-30 s, one person, single take, no cuts) and exactly one reference image of the character,
and the output is as long as the clip. The prompt only dresses the scene - wardrobe, setting,
mood - never the motion or the camera. When the character is the user's AI Blogger, take
`blogger_motion` instead: it builds the full-body frame for the clip's ratio (ai-blogger.md).

## Audio references

`referenceAudioUrls` on `generate_video` takes tracks (mp3/wav) the model borrows a voice, timbre
or rhythm from. `seedance-2-5` and `seedance-2-6` take up to ten, `happywan`/`happywan-prime` up to ten of 2-45 s with
45 s in all, and `wan3`/`wan3-prime` and `muse-video-2` up to five; `list_models`
reports `max_audios` per model, and everything else refuses. The provider needs at least
one photo or clip attached alongside - audio on its own is refused
(`audio_requires_visual_reference`); `seedance-2-6` is the exception and takes a track alone. Bind each in the prompt as `@Audio1` (`Audio 1` on HappyWan,
which numbers photos, clips and tracks separately: `Image 3`, `Video 2`, `Audio 1`), the same way
clips are bound: an unbound track is ignored.

## References beside a continuation

`extend_video` takes `referenceImageUrls`, `referenceVideoUrls` and `referenceAudioUrls` too, on
the models that accept references beside a continuation. `seedance-2-5` and `seedance-2-6` take photos, clips and
audio; `happywan` takes up to fifty photos, nine clips and ten tracks; `muse-video-2` takes up to
twenty photos and five tracks but no clips; `omni` takes PHOTOS beside
its continuation (a photo attached to an extend turn really is used - a car photo put the car in
the continuation) but no clips; Veo continues from the footage
alone and refuses references rather than dropping them silently.

The numbering shifts by one: the source clip itself is `@Video1`, so your clips start at
`@Video2`, and one fewer fits than on a fresh render. Their seconds count towards the provider's
total video budget TOGETHER with the source, so a long source leaves little room - trim the
references rather than sending more of them.

## Continuing backward

`extend_video` with `direction="backward"` (`seedance-2-5`, `seedance-2-6`, `happywan`, `happywan-prime`) writes a
prequel: the new segment is stitched IN FRONT of the clip. The source is still `@Video1`, but now
it is where the new shot
must end, not where it starts. Write the moments before the clip opens and land on its first frame:
the same subjects, poses and framing at the instant the clip begins. Do not describe what the clip
itself shows. The price and the steps are the same as forward; `list_models` reports
`extend_directions` per model, and a forward-only model refuses rather than extending the wrong way.

On both Seedance models an extension costs (source seconds + added seconds) at the tier's rate, so a
long source makes it dearer; quote it with `estimate_cost`.

## Continuing at both ends

`direction="both"` (`happywan`, `happywan-prime`) adds a lead-in AND a continuation in one render:
`durationSeconds` is how many seconds to add, split between the two ends. Write the moments before
the first frame, then the moments after the last one; the source in between is kept. Unlike the
other directions it returns the WHOLE new clip, not a segment stitched to the source, so there is
no seam and no stitching fee, and its new first and last frames are the ones to extend next. On
HappyWan every direction adds 2 to 45 s and is paid as the seconds the model renders (for `both`,
the whole clip) plus the source seconds it reads (up to 45), at the tier's rate; quote it with
`estimate_cost`.

## Drafts and finals

`generate_video` with `draft=true` on `seedance-2-5` or `kling-4-5` renders a 480p take for a fraction of the price.
Iterate on drafts, then `finalize_draft` the one the user picks: the provider re-renders THAT take in
1080p with the same seed, prompt, references and sound. It is a new render, not an upscale, so fine
texture, tiny text and crowds can shift slightly. A draft can be finalized once, within 7 days (14 on `kling-4-5`), and
cannot be extended or upscaled; a 1080p final extends in 1080p at the 1080p price. On `kling-4-5` a
draft is 9 credits per 5 s and its final 35; that model never extends, so its final is where the shot ends. Drafts do not
combine with keyframe anchors (`startImageUrl`/`endImageUrl`).

When the user already knows the shot, skip the drafts: `quality="hd"` renders `seedance-2-5`
straight to 1080p at the same 1080p price a final costs (about 100 credits per 5 s). Drafting
first pays off only when there are several takes to choose from. `seedance-2-6` has no draft and no
480p: try the idea on `seedance-2-5`, or render 720p straight away. `list_models` reports
`supports_hd`.

Every model with more than one resolution takes the same `quality` parameter; the tier a model
offers is in its row of [selection.md](../../mira-video-prompting/references/selection.md).
`sd` is the tier below the standard one (720p on `kling`, `kling-turbo`, `kling-motion`, `minimax`,
`wan3`, `wan3-prime`, `happyhorse`; 360p on `omni`) for cheap tries, `ld` is 480p on `wan3`,
`wan3-prime`, `happywan` and `happywan-prime`, `hd` is 1080p on `kling-4`, `seedance-2-5`, `seedance-2-6`, `omni`,
`happywan` and `happywan-prime` (720p is their base, 1080p costs twice as much), `uhd` is 4K on
`kling`, `omni` and `seedance-2-6` (178 credits per 5 s; its 720p is 45 and 1080p 110). Each tier has its own price - quote it with `estimate_cost` - and a tier the
model lacks
is refused before any charge. `runway` renders at one resolution.

## MOV master

`outputFormat="mov"` on `generate_video` with `seedance-2-5` or `seedance-2-6` also returns the
provider's MOV file for editing (the result's `master_mov`) next to the MP4, at the same price. Every
other model refuses it (`output_format_not_supported`) before any charge. Extensions come as MP4 only.

## Seeds

Most models ignore the seed. Reuse it together with a lightly edited prompt for a close
variation; a model change discards it.

## When a call fails

- 401 on `tools/call`: the sign-in was not completed. Ask the user to finish it in the browser.
- `out_of_credits`: say so plainly and stop. Do not retry with a cheaper model unasked.
- `moderation_blocked`: the provider refused the input. A refused face on `seedance-2-5` or `seedance-2-6` has already
  been retried once as a temporary asset and, failing that, as a composed start frame; a
  refusal after both means the photo will not pass -
  describe the person instead of attaching it. Do not resubmit the identical call in a loop:
  the face screen is not deterministic, but a second identical call costs the user the wait
  again. A refusal on reference CLIPS is final: see above.
- `still_running` from `wait_for_generation`: call it again. Video routinely needs three or four
  calls.
- An unknown model id does not error; it falls back to the registry default. Check with
  `list_models` when unsure.
