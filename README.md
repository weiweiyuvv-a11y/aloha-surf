# 🌺 ALOHA SURF

A 3D endless surfing game set in Hawaii, styled like a mid-century American travel poster — silkscreen sunset bands, a striped retro sun, paper-cut teal waves, halftone dots and film grain.

**▶ Play it:** https://weiweiyuvv-a11y.github.io/aloha-surf/

![style](https://img.shields.io/badge/style-1962%20travel%20poster-ff6b4a) ![engine](https://img.shields.io/badge/engine-three.js-11616b)

## How to play

| Action | Control |
|---|---|
| Steer | `←` `→` or `A` `D` (drag on touch) |
| Jump | `SPACE` (tap on touch) |
| Backflip (+250) | press `SPACE` again mid-air |

Collect hibiscus flowers 🌺, dodge rocks and buoys. Three lives, the swell keeps getting faster. Best score is saved locally.

## Tech

A single `index.html` — no build step.

- **three.js** with custom GLSL shaders: hard-banded sunset sky dome, quantized-color ocean with a shared CPU/GPU wave function, louvered retro sun
- Toon-stepped lighting (3-step gradient map) for the silkscreen look
- CSS print-texture pass: halftone dots, animated paper grain, vignette
- WebAudio: procedurally sequenced exotica loop + combo-pitched pickup sounds

## Run locally

```sh
python3 -m http.server 8741
# open http://localhost:8741
```

---

🤖 Built with [Claude Code](https://claude.com/claude-code)
