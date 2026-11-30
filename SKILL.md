---
name: authentic-print-texture
description: >
  Make a design or animation feel retro and authentic by stealing real
  texture from scanned vintage print. Use when the user says "this texture
  looks fake", "make it feel retro / authentic / printed", "add print
  texture", or hands over a flat digital design that feels too clean.
  The texture comes from a real scanned magazine or print ad — never from
  a generated texture pack — then it is isolated with a high-pass filter,
  laid over the design in Overlay blend mode, dialled in with Levels,
  and finished with a touch of chromatic aberration to recreate the
  print's colour misregistration. Source: Chris Moran, "The secret to
  authentic textures" (YouTube Short, 38 s).
license: MIT
metadata:
  author: Nebula Audio USA
  version: "1.0.0"
  category: design
---

# Authentic Print Texture

Make it feel printed — by using print that actually was.

## When to use

- A design or animation looks flat, too clean, or "fake" and the user
  wants it to feel retro, printed, or authentic.
- The user wants a texture overlay and you are tempted to reach for a
  generated texture pack or an AI paper texture — do this instead.
- Retro poster / album-cover / Shorts-thumbnail work where the era
  matters (60s/70s print-ad look, halftone dots, paper grain).

## When NOT to use

- The look needs to be clean and modern — the whole point here is
  visible imperfection.
- You have no real printed source to scan. A generated texture is the
  "fake one" this skill exists to avoid; if there is no scan, say so
  instead of faking it.
- Photorealistic work — this is a print-design technique, not a photo
  treatment.

## The core idea (from the video, verbatim in spirit)

> "This texture feels retro and authentic, but if I remove it, or
> replace it with a fake one, it loses that feel. The reason it looks
> authentic is because it is."

The texture in the video came from a 70s magazine the creator found at
a thrift store — a 1965 Ford print ad ("Look into the many worlds of
total performance for 1965… best year yet to go Ford!"). The red
background of his finished poster IS the scanned red field of that ad,
halftone dots and all. Nothing about the grain was drawn or generated.

## Procedure

### 1. Get a real printed source

- Find a physical magazine, newspaper, or print ad from the era you
  are imitating. Thrift stores, flea markets, old magazine bins.
  The video's source was a 70s magazine; the ad inside it was from 1965.
- Pick a page with a large, fairly flat area of colour or tone — that
  flat area is your texture. The video uses the ad's solid red field.
- **Match the era to the look.** A 70s magazine gives a 70s feel
  (coarse halftone, warm paper). A 90s magazine gives a different
  grain. Do not use a 2020s glossy page for a 1965 look.

### 2. Scan it

- Scan the page at high resolution (300 dpi minimum; 600 dpi if the
  halftone dots are part of the look — you want the dots resolved, not
  mush). Flatbed scan, no phone photo: a photo adds its own lens
  distortion and uneven light.
- Keep the scan as-is: do not denoise, do not sharpen, do not
  "clean it up". The dust, the paper grain and the halftone rosettes
  ARE the texture.

### 3. Isolate the texture with a high-pass filter

> "First I scanned the magazine and found that if I used a high-pass
> filter, it isolated and lifted those beautiful details from the rest
> of the design."

- In Photoshop: duplicate the scan, `Filter > Other > High Pass`.
  In After Effects: the same idea — a High Pass effect on the texture
  layer (the video's timeline shows a layer named "Highpas").
- What it does: it throws away the broad colour and tone and keeps
  only the fine detail — halftone dots, paper grain, ink flecks,
  scratches. That detail layer is the texture.
- Radius is a judgement call, not a fixed number — the video gives no
  value. Start around 2–5 px at 1080p and look at the result: you want
  the grain visible, the picture content gone. If you can still read
  the ad's headline in the high-pass layer, the radius is too high.

### 4. Lay it over the design in Overlay

> "In After Effects, I set it [to] overlay…"

- Place the high-pass texture layer above your design.
- Set its blend mode to **Overlay** (After Effects / Photoshop blend
  mode menu — the video shows the cursor landing on Overlay).
- Overlay lets the texture's light and dark grain modulate the design
  underneath without shifting its colours. It is the whole reason the
  red field in the video still reads as red while showing print grain.

### 5. Dial the strength in with Levels

> "…and added a levels effect to dial in how strong the details
> appeared."

- Add a **Levels** effect to the texture layer (After Effects:
  `Effect > Color Correction > Levels`).
- Pull **Input Black** up and **Input White** down to control how
  much of the grain survives. Narrowing the range weakens the
  texture; widening it strengthens it. This is the volume knob for
  the whole technique — the video shows the Levels panel being
  adjusted on the texture layer.
- No fixed numbers were given in the video. Do not invent a preset:
  adjust while looking at the design at 100% zoom until the grain
  reads as print, not as noise.

### 6. Recreate the print's colour misregistration

> "I also recreated the magazine's slight color misregistration with
> a touch of chromatic aberration on the text and graphic elements."

- Old print never registered its colours perfectly — the cyan,
  magenta and yellow plates sat a fraction off each other, so edges
  split into faint colour fringes.
- Add a **touch** of chromatic aberration to the text and graphic
  elements (not the whole frame). The video uses the **Quick
  Chromatic Aberration 3** effect (Plugin Everything, After Effects).
- Keep it subtle: at full strength it reads as a glitch effect, not
  as print. You should have to look for it — a faint red/cyan fringe
  on hard edges, like the video's title type.

### 7. Stop when the imperfections read

> "Those tiny imperfections are what I think make it feel so real."

- The finish line is not "more texture". It is: the design looks
  like it was printed, handled, and scanned — grain, a couple of
  scratches, slightly off-register colour — and nothing more.
- Compare with the texture layer off. If removing it makes the design
  feel flat and digital again, the texture is doing its job. If
  removing it changes nothing, it is too weak; if the design looks
  dirty, it is too strong.

## Worked example (the video's own poster)

- **Subject:** a retro car poster — blue 1965 Ford Galaxie cutout,
  headline "this TEXTURE", headlight beams.
- **Source:** a 1965 Ford print ad scanned from a 70s magazine found
  at a thrift store. The poster's red background is the ad's own red
  field, not a colour swatch.
- **Texture:** high-passed scan of the ad, Overlay blend mode over
  the whole poster, Levels to set the grain strength.
- **Finish:** a touch of chromatic aberration on the headline type
  and the car's graphic edges, recreating the ad's misregistration.
- **Result:** the poster reads as a printed artefact, not a digital
  mockup — because the texture in it is a real printed artefact.

## What to check when the result is off

| Symptom | Cause | Fix |
|---|---|---|
| Texture looks fake / plasticky | It is a generated or stock texture, not a real scan | Rescan a real printed page; do not substitute a texture pack |
| Grain is invisible | Levels range too narrow, or high-pass radius too low | Widen the Levels input range; raise the high-pass radius until the dots read |
| Design looks dirty / noisy | Levels range too wide, or texture opacity too high | Narrow the Levels range; lower the texture layer opacity before touching anything else |
| Colours shifted / muddy | Wrong blend mode (e.g. Multiply or Soft Light instead of Overlay) | Set the texture layer to Overlay and re-check |
| Chromatic aberration reads as a glitch | Too much aberration, or applied to the whole frame | Apply only to text/graphic elements, at a fraction of the default strength |
| The ad's words or pictures show through the texture | High-pass radius too high — broad content survived | Lower the radius until only grain remains |
| Wrong era feel (too coarse / too fine) | Source print is from the wrong decade | Re-source: match the magazine's era to the look you want |

## Verification (do this before showing the result)

1. Toggle the texture layer off and on. The design must feel
   noticeably flatter with it off — otherwise the texture is too weak.
2. Zoom to 100% on a flat area. You should see halftone dots or paper
   grain, not smooth digital noise and not the source ad's content.
3. Check the headline edges: a faint colour fringe is correct; a
   strong RGB split is too much aberration.
4. Confirm the source: the texture must come from a real scan. If
   anyone asks "where did this texture come from", the answer is a
   named physical object (magazine, issue/ad, page) — never "a pack".

## Notes and limits (flagged, not verified)

- **No exact numbers were given in the video** for the high-pass
  radius or the Levels input values. The on-screen Levels readout is
  visible while being dragged but no final value is stated. Do not
  quote a number as "the video's setting" — set by eye per step 5.
- The transcript was produced locally with faster-whisper (tiny
  model); two words were corrected from context — "thrift store"
  (heard as "third store") and "colour misregistration" (heard as
  "color mist registration"). The video's own frames confirm both:
  the physical magazine is shown on a desk, and the aberration
  demo shows the colour plates splitting.
- The "Example Palette N1" panel visible in the After Effects UI is
  the creator's colour-palette tool, not a step in the technique —
  the video never says to sample a palette from the magazine.
- Copyright: the technique reuses a scan of a real print ad. A
  texture lifted from a copyrighted ad is fine as a grain layer in
  your own design work, but do not reproduce the ad's artwork,
  headline, or branding as the design itself.
