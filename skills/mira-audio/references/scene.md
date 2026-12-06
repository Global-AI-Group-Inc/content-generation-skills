# Audio scene

`generate_audio` kind `scene` runs Seed Audio 1.5 by ByteDance: ONE pass renders the spoken
lines, the music and the sound effects together in a single, already mixed track. For a radio ad,
an audio drama, a podcast cold open with a bed under it, a game or film temp track, a character
line with its room around it. When the user wants a voice, music and sounds at once, this is
one call instead of speech + music + sfx and a mix.

## The call

```
generate_audio {"kind": "scene", "text": "A tired male detective in his fifties, low, slow and husky, says: \"It was raining the night she walked into my office. I should have known better.\" Steady rain against a window, a slow jazz piano and a soft upright bass under the voice, a distant police siren at the end."}
```

- `text` is the whole scene, up to 5000 characters: who speaks and how, the exact lines in
  quotes, then the music and the effects and when they come in.
- The lines are spoken word for word, in their own language: 29 languages, among them English,
  Chinese, Japanese, Korean, Spanish, French, German, Portuguese, Russian, Arabic and Hindi;
  English takes British, American and Indian accents. Write the directions in English.
- Up to 6 minutes of audio per call. The length follows the lines and the directions:
  `durationSeconds`, `voiceId` and `model` do not apply.
- It always needs spoken lines. Pure music goes to kind `music` (music.md), a lone sound to kind
  `sfx` (sfx.md); a scene without lines is refused.

## Writing the scene

Order the text the way a director briefs a recording: the speaker, the line, what is around it.

1. **The speaker.** Gender, age, timbre, accent, pace, emotion: "an upbeat female host, bright and
   fast, American accent". Two speakers: describe both, then alternate their lines.
2. **The lines.** In quotes, exactly as they are to be heard. Punctuation shapes the delivery.
3. **The sound.** The music (genre, instruments, energy) and the effects (source, space, distance)
   with when they happen: "under the voice", "after the line", "at the end".
4. **Timing.** Marks like `[0s:4s]` or `[2s:6s]` before a line or a sound place it in time.

```
[0s:3s] A door creaks open in a quiet stone hall. [3s:9s] An old woman, slow and warm, Scottish accent, says: "You found it, then. Sit down, the tea is still hot." A kettle whistles softly in the background, a crackling fireplace under the whole scene.
```

## Keeping a voice

By default the voice follows the description, so it changes from call to call. To keep one voice
across scenes, pass up to 3 of the user's OWN earlier speech, dialogue or scene generations as
voices and name them in the text as `@Audio 1`, `@Audio 2`, `@Audio 3`:

```
generate_audio {"kind": "scene",
  "referenceAudioGenerationIds": ["<speech generation id>", "<another one>"],
  "text": "@Audio 1 says, worried: \"Did you hear that?\" @Audio 2 answers in a whisper: \"Stay behind me.\" Wind howls outside, a floorboard creaks right next to them."}
```

- Each voice is a finished audio generation of this account, 2-30 seconds long (find them with
  `list_generations` kind `audio`). Uploads, dubs and voice-changed clips are not accepted: a
  scene never clones a third person's voice.
- Instead of voices, a portrait can choose the voice: `referenceImageUrl` (an image from
  `upload_reference_image` or a Mira image) or `bloggerId` (the AI Blogger's portrait). Voices or
  a portrait, not both. Photos of real people may be refused by the provider.

## Price

A scene is billed per second of the finished track. The call reserves an estimate from the text
and returns the unused part when the track is ready; a longer scene is never charged extra.

```
estimate_cost {"kind": "audio", "model": "scene", "chars": 600}
```

## After

The result is an mp3 in `urls[0]`. Like any track it can go to `lipsync_video` as
`audioGenerationId`, or later become a voice for the next scene.
