---
title: Noise Ordnance
tagline: A neural denoiser you can steer.
tagline_em: DeepFilterNet's brain, your hands on the controls.
formats: LV2 · VST3
theme_bg: #050a06
theme_panel: #14241a
theme_panel_edge: #2a4a2e
theme_text: #c8f0c8
theme_muted: #6a9a6e
theme_dim: #5d845d
theme_amber: #4ade80
theme_led: #33ff66
stats:
  - "+53.4 dB | Hiss reduction, gated drill"
  - "+58.7 dB | Combo drill, noisy speech"
  - "+76.5 dB | Hum reduction, gated drill"
links:
  - "Documentation | https://plugins.johnpeterman.me/noise-ordnance"
  - "Source | https://github.com/johnmp4/noise-ordnance"
  - "Releases | https://github.com/johnmp4/noise-ordnance/releases"
  - "Issues | https://github.com/johnmp4/noise-ordnance/issues"
---

A free, open-source neural denoiser for recorded speech: podcast
dialogue, voiceover, audiobook narration, video dialogue. On Linux
(LV2 and VST3), Windows (VST3), and macOS (VST3, Intel-only, macOS 10.15 and newer). Instead of a black box, you get nine
controls over how hard it works, and a monitor that lets you hear
exactly what's being removed.

Built on [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet),
running DF3, the post-production model. A traditional notch-filter
bank handles mains hum ahead of the model. Latency is reported to
the host for delay compensation: 5616 samples (117 ms at 48 kHz), from the
model's lookahead, on tracks you have already recorded.

Tune it by ear: enable Delta Monitor, set Aggressiveness to full,
and listen to what's being removed. Lower Aggressiveness until the
voice in the delta is faint. That's your sweet spot.

## What it does

- Hiss and broadband noise, via the DeepFilterNet model
- Hum, via a notch-filter bank ahead of the model (50 or 60 Hz mains)
- Reduction: the wet/dry mix, with smoothed transitions so automation doesn't zip
- Aggressiveness: a cap on how deep the cuts go, the knob that keeps the metallic edge out
- Postfilter Strength: DeepFilterNet's perceptual cleanup stage (0 = off)
- Delta Monitor: listen to dry-minus-wet, hear exactly what's removed
- Bypass that keeps timing: delayed dry at full reported latency, so A/B comparisons don't shift — including with the host's own bypass button

## Before / after

The same recorded speech clip, with hiss and mains hum — first raw, then through Noise Ordnance, dialed in for this voice.

**Before: raw clip, hiss and hum untouched.**

<audio controls>
  <source src="../../tests/drills/paint-drying-combo.wav" type="audio/wav">
  Before: raw noisy clip.
</audio>

**After: the same clip through Noise Ordnance.**

<audio controls>
  <source src="./paint-drying-combo-denoised.wav" type="audio/wav">
  After: through Noise Ordnance.
</audio>

## Who it's for

- Podcast, voiceover, audiobook: recorded tracks, where latency is irrelevant.
- Video dialogue: location audio cleanup in Ardour, REAPER, and VST3 editors on Linux, Windows, and macOS.
- Streamers with a DAW chain: mic through Ardour or REAPER into OBS, when the built-in suppression isn't enough for heavy or non-stationary noise. Set the OBS Sync Offset to -117 ms at 48 kHz to compensate for the plugin latency.

## Under the hood

- Open source, MIT. Source, releases, and issues are linked below.
- Runs at 128-sample blocks in Ardour and Carla: inference lives on a worker thread, so the audio thread stays clear of the model's deadline.
- Tested, not just built: the unit suite covers block-size invariance, exact latency, and bypass alignment, and the drill suite gates hiss and hum on real speech, not tones.
- Install from the [release](https://github.com/johnmp4/noise-ordnance/releases): download the zip for your OS, unzip, and copy the bundle where your host looks (Linux `~/.lv2` and `~/.vst3`; Windows `C:\Program Files\Common Files\VST3`; macOS `~/Library/Audio/Plug-Ins/VST3`). The models are included in the bundle. On macOS, the build is not signed or notarized, so the first host scan or load may be blocked and the plugin may not appear: open System Settings → Privacy & Security (older macOS: System Preferences → Security & Privacy → General), click **Open Anyway** for Noise Ordnance, then rescan plugins in your host. To build from source instead, see [Building](docs/#building).
