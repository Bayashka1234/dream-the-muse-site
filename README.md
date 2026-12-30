# Dream The Muse — GENESIS Ω

Dream The Muse is a multimedia concept project by **Darya Bayandina**: experimental electronic music and digital visuals in the author's genre, Neon Demonic Slowrave.

**GENESIS Ω** is an interactive audiovisual piece: a real-time, physically inspired visualization of a black hole with a 105.2 Hz tone. Vector: 387 → 1052 → ∞.

> GENESIS Ω is an artistic work, not a scientific simulation.

## Abstract

The piece explores the border between physical reality and digital consciousness. Light bends around a singularity, forming a shadow, a photon ring and an accretion disk, while a low-frequency tone forms the base of the sonic atmosphere.

## Technical stack

- **Platform:** a single HTML file, WebGL 1.0, no external dependencies. Optimized for mobile Safari (iPhone).
- **Rendering:** real-time ray marching in a fragment shader (110 steps per pixel), adaptive resolution, WebGL context-loss recovery.
- **Gravity:** light bending inspired by Schwarzschild null geodesics (horizon r = 1, photon sphere r = 1.5).
- **Accretion disk:** begins at 3 r_s, Keplerian rotation, Doppler beaming and gravitational redshift.
- **Singularity Armor:** a segmented obsidian shell with gold veins and counter-rotating plates.
- **Audio:** Web Audio API oscillators at 105.2 Hz with harmonics (210.4 and 315.6 Hz) and a slow LFO. Headphones or speakers are recommended; phone speakers reproduce low frequencies poorly.

## Structure

I. Darkness · II. Fractal Cathedral · V. Shadow Mimicry · VI. Singularity Armor (title card: DREAM THE MUSE)

## Mathematical and lore note

Mathematical notation used in the project, including the Riemann hypothesis notation and the formula P_XVI(t), serves as a symbolic motif in a fictional canon (Living Codex II, Level XVI, the Ksor'ael dimension). It is not a proof or a scientific claim.

## How to run

Open `genesis.html` in any modern browser (on iPhone, tap the start button, then SOUND to enable audio). The site is `index.html`.

## Accessibility

The visuals avoid flashing faster than 3 times per second. The site animation respects the system setting for reduced motion.

## Contact

Darya Bayandina · info@dreamthemuse.com

© 2026 Dream The Muse. All rights reserved.
