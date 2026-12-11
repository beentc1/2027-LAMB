# 2027-LAMB

A looping pixel animation for 2027, the Year of the Red Sheep (정미년 · 丁未年).

Four red lambs leap in a ring around three candles. The candles are the only light, so the floor brightens near them and fades into the dark, and the lambs cast long, flickering shadows outward.

**Live:** https://beentc1.github.io/2027-LAMB/

## Looks

The animation cycles through four looks, one per quarter of the 9-second loop, with a pixel-dither dissolve between them:

- **ASCII**: the frame typed out in characters
- **Mono W**: one-bit black and white
- **Pixel**: twelve colours (seven greys and five reds)
- **Mono R**: one-bit black and red

A CRT-style screen texture (glow, scanlines, vignette, grain) and a subtle ink-on-paper texture sit on top.

## Controls

| Group | Control |
| --- | --- |
| Graphics | Style (Auto, ASCII, Mono W, Pixel, Mono R) · Resolution (Fixed or Random per style, rows) |
| Frame | Aspect ratio (Fit, 16:9, 9:16, 1:1, 4:5) |
| Playback | Play / Pause · Time scrubber |
| Effects | Paper · Glow · Scanlines · Vignette · Grain |
| Export | Save video (one seamless 9-second loop) · Save PNG (current frame) |

Keyboard: `P` style · `+` / `−` resolution · `Space` play · `H` hide the panel

## Notes

- Everything is one self-contained `index.html`: canvas 2D, no build step, no dependencies.
- Every motion repeats a whole number of times in 9 seconds, so the exported video loops without a seam.
- Video export uses the browser's `MediaRecorder` (MP4 where supported, otherwise WebM) and records in real time, so keep the tab visible while it records.
