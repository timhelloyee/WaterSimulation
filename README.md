---
title: Realistic Water Simulation
emoji: 💧
colorFrom: blue
colorTo: indigo
sdk: static
app_file: index.html
pinned: false
license: mit
short_description: Interactive WebGL water — touch or drag to make waves
---

# 💧 Realistic Water Simulation

An interactive, real-time water surface that runs entirely in the browser — no
backend, no dependencies, one `index.html`. Works with **mouse click/drag on
desktop** and **touch/slide on phones** (multi-touch supported).

## Physical features

| Feature | How it's done |
|---|---|
| Waves | GPU wave-equation solver (512² ping-pong half-float textures, fixed 120 Hz steps) |
| Color & deepness | Per-channel light absorption through a varying depth field (red dies first, like real water) |
| Transparency | Refraction of the sandy floor + pebbles, distorted by the surface normal |
| Caustics | Real caustics derived from the simulated wave curvature, plus animated sunlight caustics on the floor |
| Reflection & glow | Fresnel-weighted sky reflection, sun glints (tight sparkle + soft halo), foam glow on energetic crests |
| Shadow | Waves cast soft moving shadows on the floor; directional sun shading on wave faces |
| Ambience | Breeze micro-ripples, drifting reflected clouds, optional rain mode |

## Controls

- **Click & drag** (desktop) or **touch & slide** (mobile) — push the water and make waves
- **Rain** — random droplets
- **Calm** — reset the surface to flat

## Deploying

### Hugging Face Space (static)

This folder *is* a ready static Space — the YAML frontmatter above configures it.

```bash
# create a Space with SDK = "static" on huggingface.co, then:
git clone https://huggingface.co/spaces/timhelloyee/WaterSimulation
# copy index.html and this README.md into it
git add . && git commit -m "Add water simulation" && git push
```

### GitHub → HF Space auto-sync

This repo ships with [.github/workflows/sync-to-hf.yml](.github/workflows/sync-to-hf.yml),
which force-pushes every commit on `main` to the Space. One-time setup: add an
`HF_TOKEN` secret with *write* access under
GitHub → Settings → Secrets and variables → Actions.

### Embedding in any website

```html
<iframe
  src="https://timhelloyee-watersimulation.static.hf.space"
  style="width:100%;height:600px;border:0;border-radius:12px"
  allow="fullscreen"></iframe>
```

## Requirements

A browser with WebGL2 + float render targets — available on essentially all
phones and PCs from the last ~6 years (Chrome, Edge, Firefox, Safari 15+).
A friendly error message is shown otherwise.
