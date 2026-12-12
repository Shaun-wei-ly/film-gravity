# Gravity

117 s / 1920×1080 / 30 fps / Chinese-language science short

![Title](docs/stills/01-title.jpg)

## Content

The subject is general relativity. The film has eight parts, beginning with Newton's law of universal gravitation and proceeding through the perihelion precession of Mercury, the equivalence principle, spacetime curvature, gravitational lensing, gravitational waves, and the event horizon.

| # | Time | Part | Length | Image |
|---|---|---|---|---|
| 0 | 00:00–00:06 | Opening | 6 s | Three star layers, very slow pan, title fade-in |
| 1 | 00:06–00:22 | Apple and Moon | 16 s | Elliptical orbit drawn over time; central mass luminous |
| 2 | 00:22–00:37 | Two Anomalies | 15 s | Precessing petals, 0.19 rad per revolution |
| 3 | 00:37–00:52 | Elevator | 15 s | 3:4 frame, internal lines oscillating at 1.1 Hz |
| 4 | 00:52–01:12 | Curvature | 20 s | 38×38 perspective grid depressed into a funnel; yaw 0.045 rad/s |
| 5 | 01:12–01:32 | Evidence | 20 s | Lensing rings; merger chirp waveform |
| 6 | 01:32–01:46 | Horizon | 14 s | Accretion disk, photon ring, black shadow |
| 7 | 01:46–01:57 | Closing | 11 s | Two lines by Wheeler |

## Method

Every frame is produced by a render function: no asset library, no generative video model, no nonlinear editing. `render(t)` accepts a time and returns the frame — the same structure as "animation as a function of time", written by hand on Canvas 2D.

The cost of this approach is that physical simulation is not possible; the gain is that any instant can be addressed, frames can be captured individually, and a parameter change requires re-rendering only.

### Layers

```
L5  Post      bloom (1/6 downsample) → vignette → grain
L4  Text      section titles / headline / formulas / subtitles
L3  Annotation  leaders + anchors + bilingual labels + readouts
L2  Subject   orbits / spacetime grid / black hole
L1  Structure polar grid / ring ticks / axes / scale bars
L0  Background nebula + dot field + 3D star field + dust
```

### 3D projection

A single `proj(cam, x, y, z)` maps points into three dimensions; points are depth-sorted, scaled by distance, and defocused according to a focal plane. Volume in the particle field and accretion disk follows from this, in about 200 lines.

### Audio

Synthesized with numpy, no sample library: D-minor drone, per-shot chords, an 8-second pulse, sparse plucks; noise sweeps at transitions and low-frequency landings at section boundaries.

## Measurement

Metric definitions and thresholds: [code-animation-skill](https://github.com/Shang-en-yee/code-animation-skill).

| Metric | First version | v4 | Reference |
|---|---|---|---|
| frame_diff | 0.10 | 1.83 | 5.73 |
| moving | 0.07 | 0.78 | 0.91 |
| coverage | 0.084 | 0.221 | 0.336 |
| luma | 13 | 18.0 | 41.6 |

Measurements are taken on source frames. Encoding alters grain distribution: the same content measures 2.1 under mp4v and 1.5 under H.264; the difference belongs to the encoder, not the content.

Reference values are inflated by 2× playback speed and high brightness and are not a target.

### Three findings

1. "Standard deviation of flat regions" is unsuitable for information density: it rewards noise and depends on overall brightness. Structural coverage is closer to actual information content.
2. Raising content-layer alpha is more effective than restructuring: increasing the main grid alpha from 0.16 to 0.30 raised frame_diff from 1.65 to 2.13.
3. Grain affects both texture and cost: it raises motion metrics while multiplying file size by roughly four.

## Files

| File | Content |
|---|---|
| `renderer/gravity.html` | Single-file renderer; opens in a browser and plays the whole film |
| `renderer/export_cdp.py` | Frame capture (headless Edge + CDP, ~0.5 s/frame) |
| `renderer/make_audio.py` | Score synthesis |
| `docs/storyboard.zh.md` / `.en.md` | Storyboard |
| `docs/stills/` | Four key frames |
| `docs/waveform.png` | Score waveform; blue lines mark cuts |
| Releases | Film `gravity-v4.mp4` |

## Reproduction

```bash
pip install opencv-python numpy scipy
python renderer/export_cdp.py --html renderer/gravity.html \
       --duration 117 --fps 30 --out film/gravity-v4.mp4
python renderer/make_audio.py score.wav --duration 117
```

Rendering requires Edge or Chrome; muxing requires ffmpeg.

## Known limitations

- Structural coverage 0.221, below the reference 0.336
- Mostly 2D; only the particle field and accretion disk are 3D projections
- No narration; the score is a structured bed, not composed to picture
- The elevator part is visually weak: a single line oscillates slowly
- The evidence part is dense: rings, waveform and subtitles run in parallel

## License

MIT.
