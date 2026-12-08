# Image models on Mira

Fourteen models, one pipeline. Every model costs three credits per image except Muse Image at one,
Seedream 5.5 at two, Seedream 5 Pro at four, Nano Banana 3 at five, Ideogram 4.5 at six and the premium tier at eight: Nano Banana Pro and GPT
Image 2.6 and 2.5 Sunburst.
Pick the pricier ones only when their strengths are needed.

## gpt-image-2

The strongest at holding a detailed commercial brief with many requirements at once: exact copy,
brand colours, camera angle, lighting, what must not change. Photorealistic products, materials
and skin. Preserves product geometry, packaging and logos. The right default for e-commerce
packshots and structured ad layouts. In this setup it returns 2:3 for every tall ratio, so a 9:16
or 4:5 that must be exact goes elsewhere.

## gpt-image-2.6-flare

The newest GPT image family at the fast three-credit tier, served straight from OpenAI. It plans
the frame before it renders, so it holds a dense brief, complex layouts, small type and the
relationships between objects better than 2.5. Everything 2.5 Flare does below holds here too:
exact ratio on a free-form canvas, legible text in any script including Cyrillic, faithful
multi-photo edits. The first pick for a text-bearing post, story or banner.

## gpt-image-2.6-sunburst

Premium. The newest family at its most detailed: planned composition, rich light, the tightest
control over edits, and it keeps one character, place or product identical across a series - Mira
draws its own characters, bloggers, locations and props on it. Honours the ratio exactly. Slower
than Flare, so not for drafts.

Both 2.6 models draw two more kinds of output. Option `format: gif` (8 credits, whatever the
quality) returns a real animated GIF next to its first frame (`files[]`, role `gif`), with
`frames` 9 (default), 6 or 16: write one short looping action - a wave, a blink, steam rising, a
logo that pops - and say it loops; no camera moves, no scene changes, no text that must change
between frames. Option `format: svg` (14 credits) returns a true vector file next to a PNG preview
(`files[]`, role `svg`) for logos, icons, badges and flat illustrations: flat fills, few shapes,
clean outlines, no photographic texture; it takes no reference photos. Option `complexity` high
(default), medium or low sets how much detail the model draws - low for clean icons and minimal
posters, free.

## gpt-image-2.5-flare

The previous GPT image generation at the fast three-credit tier, served straight from OpenAI. The same
brief-holding, product fidelity and multi-photo edits as gpt-image-2, plus legible in-image text in
any script including Cyrillic, and it renders the exact requested ratio on a free-form canvas: a
9:16 story really is 9:16. The first pick for a text-bearing post, story or banner, and for a
faithful edit of the user's own photo when the premium tier is not needed. Carries lettering from
a reference verbatim.

## gpt-image-2.5-sunburst

Premium, previous generation. The same family at its highest quality setting: sharper detail, richer light and shadow,
and the tightest control over edits, changing only what you name and keeping the rest of the
reference. Production-ready campaign creative, polished product imagery, an edit that must stay
faithful. Honours the ratio exactly. Slower than Flare, so not for drafts.

## nano-banana-pro

Legible in-image text in any language and the only model to trust with Cyrillic. Headlines,
prices, offers, packaging copy, posters, infographics, diagrams. One design that must exist in
several languages. Many reference photos blended while several people stay recognisable. Honours
tall ratios. Premium price. Option `web_search: true` grounds it in Google Search, so a real
landmark, a current product or a recent event comes out recognisable when you name it.

## nano-banana-3

Google's newest Nano Banana (December 2026, it replaced 2.1), five credits. The sharpest legible
text of the Nano Banana line in any language including Cyrillic, infographics, diagrams and
layouts with several text blocks; put every word in double quotes with its place and look, and
write prose rather than tags. The only model with the panoramic ratios 21:9, 4:1 and 8:1 (wide
banners, site headers, strips) and 1:4 and 1:8 (tall scrolls, skyscraper banners); describe a
panorama along its long side - what sits left, centre and right - so it reads as one continuous
scene. Holds every ratio exactly and goes up to 8K. Draws a true transparent background
(`background: transparent` - an RGBA PNG for stickers, icons, logos and cut-outs): describe only
the subject and its edges, say where glass, smoke or hair is see-through, and never mention a
checkerboard, a white, black or plain backdrop - that paints the backdrop in. Takes up to fourteen
reference photos (ten objects and four people); to change one element of a photo, say to change
only that element and keep everything else exactly as it is. For the hardest multi-person blends
and maximum polish, nano-banana-pro is still the pick. With options `format: svg` (12 credits) it
returns an editable layered SVG next to a PNG preview (`files[]`, role `svg`) - for logos, icons,
flat illustrations and simple posters, not for photographs; keep the shapes flat and few. Over a
finished image the same model also upscales to 2K / 4K / 8K, cuts a subject onto transparency,
splits a picture into full-canvas layers and changes only a masked area: those are their own tools
(`upscale_image`, `cutout_image`, `split_image_layers` with engine `nano-banana-3`, `edit_image_area`),
see mira-generate media-ops.md.

## seedream-4

Keeps one product or one character consistent across several reference photos. The model for a
series: the same SKU in six scenes, the same person in a campaign. Honours tall ratios. Renders
at 1728x3072 on 9:16, three times the pixels of gpt-image-2, so skin, fabric and food close-ups
belong here.

## seedream-4k

The same model at 4K, up to 4096 px. Only for print, large format or a hero visual where fine
detail is inspected. For a social post it is waste.

## seedream-5-pro

ByteDance's flagship, four credits. Photoreal at true 2K on the exact requested ratio: skin,
fabric, glass and metal read as photographed rather than rendered, and light stays motivated
across the frame. Keeps one product or one person identical across several references and
follows a long, structured brief. Premium product and lifestyle stills, close-ups where texture
is inspected. Keep on-image text to a short line in quotes. Served straight from ModelArk; if
ByteDance is saturated the same model is delivered through Pika.

## seedream-5.5

ByteDance's newest Seedream, two credits. Photographic realism at 2K: skin with real texture,
fabric, glass and metal, at half the price of Seedream 5 Pro. The most careful editor in the
lineup: on an attached photo it changes only what the brief names and leaves every other region
as it was, so one image can be refined step by step, each result fed back as the next reference.
Option `background: transparent` returns a PNG with a real alpha channel, for stickers, cut-outs
and design assets. Ratios are 1:1, 3:4, 2:3, 9:16, 4:3, 3:2, 16:9 and 21:9; it has no 4:5 or
5:4. Option `resolution: 4k` (5 credits, up to 3840x2160) is for print and big screens only.
Keep on-image text to a short line in quotes.

## muse-image

Meta's model, one credit, the cheapest in the lineup. It reasons over the brief in several
passes and checks itself against live web and image search, so real places, landmarks,
products and current designs come out recognisable: name them plainly instead of describing
them from memory. Holds the requested ratio and sizes the canvas itself. Good for a scene that
must show something real and specific, and for cheap drafts and variations. Keep on-image text
short.

## ideogram-4.5

Ideogram's typography and graphic-design model, six credits. Posters, covers, packaging, signage,
logos and editorial layouts where the lettering is the design. Open with the medium and the
layout zones, give every word that must appear in double quotes with its placement, size, case,
weight and type character, then describe the picture under the type. The brief is rendered
exactly as written - nothing rewrites it - so say everything explicitly. Holds the exact ratio.
With photos attached it edits the FIRST one (add a headline, swap a label, restyle the
background) and takes the rest as references. Latin and short Cyrillic lines render cleanly; for
long Cyrillic copy take gpt-image-2.6-flare.

## flux

The fastest. Quick drafts, mood exploration, variations the user will iterate on. Its in-image
text is the weakest of the lineup; never pick it for copy. Returns 2:3 for tall ratios.

## Resolution

GPT Image 1K (default) / 2K / 4K, priced as a multiple of the quality level; Nano Banana Pro 2K / 4K;
Nano Banana 3 1K (4 credits) / 2K (5) / 4K (10) / 8K (28) - 8K only for print or a giant screen; Seedream 4 2K / 4K at no extra cost; Seedream 5.5 2K / 1.5K / 1K at one
price. FLUX.2 Pro 1K (default) or 2K - up to 4 MP in the exact ratio, five credits instead of three.
Seedream 5 Pro and Ideogram 4.5 render 2K by default and offer 1K at the same price; neither goes
higher. Ideogram 4.5 also has its own quality level: high (default, 6 credits), medium (4) or
low (2) - low is enough for a layout draft, keep high for the final poster. Muse Image has no resolution choice. Pick the larger tier only when the image will be printed
or shown big: it does not make a mid shot more detailed by itself (optics.md).

## How many reference photos

GPT Image 2, 2.5 and 2.6 take up to 16; Nano Banana Pro and 3 up to 14; Seedream 4 and 4K up to 14;
Seedream 5 Pro and 5.5 up to 10; Muse Image up to 10; FLUX.2 Pro up to 8; Ideogram 4.5 up to 5 (the
first one is the canvas it edits). An attached AI Blogger, location, product or film cast takes its
slots first, so fewer of the user's own photos fit; anything past the cap is dropped from the end.
More references is not better by itself: name in the prompt what to take from each one.

## The rule that outranks the rest

Aspect ratio overrides everything above. When the ratio must be exact, pick gpt-image-2.6-flare,
gpt-image-2.6-sunburst, the 2.5 pair, nano-banana-pro, nano-banana-3, muse-image, ideogram-4.5 or a seedream model.
The panoramic 21:9, 4:1, 8:1, 1:4 and 1:8 exist only on nano-banana-3; any other model renders
them 1:1. Leave the model empty only if nothing
fits; it then falls back to gpt-image-2.
