# Authentic Print Texture

**Version 1.0.0** — Make a design feel retro and authentic by stealing real texture from scanned vintage print.

Fake texture overlays kill the retro feel. This skill does the real thing instead: take texture from a real scanned magazine or print ad, isolate the halftone dots and paper grain with a high-pass filter, lay it over the design in Overlay blend mode, dial the strength in with Levels, and finish with a touch of chromatic aberration to recreate the print's colour misregistration.

Source: Chris Moran, "The secret to authentic textures" (YouTube Short, 38 s) — the technique in the video is a 1965 Ford print ad scanned from a 70s magazine; the poster's red background *is* the ad's own red field, halftone dots and all.

## Install

Works in Claude Code, Antigravity / Gemini CLI, Muse, or any agent that loads skills from a folder (SKILL.md format).

```bash
# Copy the skill into your skills folder, e.g. Claude Code:
cp -r authentic-print-texture ~/.claude/skills/
# Antigravity / Gemini CLI: copy to your skills directory and restart the agent.
```

## How it works

1. **Get a real printed source** — a physical magazine, newspaper, or print ad from the era you are imitating. Pick a page with a large, fairly flat area of colour; that flat area is your texture.
2. **Scan it** — flatbed scan, 300 dpi minimum (600 dpi if the halftone dots are part of the look). Do not denoise, sharpen, or "clean it up".
3. **Isolate the texture with a high-pass filter** — it throws away the broad colour and tone and keeps only the fine detail: halftone dots, paper grain, ink flecks, scratches.
4. **Lay it over the design in Overlay** — the grain modulates the design underneath without shifting its colours.
5. **Dial the strength in with Levels** — pull Input Black up and Input White down on the texture layer. This is the volume knob for the whole technique.
6. **Recreate the print's colour misregistration** — a touch of chromatic aberration on the text and graphic elements only, never the whole frame.
7. **Stop when the imperfections read** — grain, a couple of scratches, slightly off-register colour, and nothing more.

## What it is not

- Not a texture pack: a generated or stock texture is the "fake one" this skill exists to avoid. If there is no real scan, say so instead of faking it.
- Not a photo treatment: this is a print-design technique.
- No fixed numbers: the video gives no exact values for the high-pass radius or the Levels inputs — set them by eye (see SKILL.md).

## License

MIT — see LICENSE.
