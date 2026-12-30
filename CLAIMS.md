# Claims and Justifications

GENESIS Ω is a physically inspired artistic visualization, not a scientific simulation. This file states what each technical claim rests on and where its limits are.

## Physics in V3 (genesis.html)

| Claim | Justification | Limit in V3 |
|---|---|---|
| Event horizon at r = 1 (units of r_s) | Schwarzschild radius r_s = 2GM/c^2 | Non-rotating black hole only |
| Photon sphere at 1.5 r_s | Unstable circular photon orbit of the Schwarzschild metric | Shown as a bright ring, not a full photon-ring image series |
| Accretion disk inner edge at 3 r_s | Innermost stable circular orbit (ISCO) of a non-spinning black hole is 3 r_s | Real disks around spinning black holes differ |
| Light bending | Light follows null geodesics of the Schwarzschild metric | Integrated step by step with a simple Euler method; the direction is renormalized every step |
| Keplerian disk rotation | Orbital angular velocity follows sqrt(M / r^3) | Disk texture is procedural noise, not a fluid model |
| Doppler beaming | Matter moving toward the observer looks brighter, matter moving away looks fainter | Brightness uses a stylized power of the Doppler factor |
| Gravitational redshift | Light climbing out of a gravity well loses energy by the factor sqrt(1 - r_s / r) | Applied to the disk emitter only |

Not physics: the Singularity Armor shell, the Shadow Mimicry spheres, the Fractal Cathedral pattern and the colors. These are artistic choices.

## Sound

- The 105.2 Hz tone, with harmonics at 210.4 and 315.6 Hz, is a synthesized sine tone made with the Web Audio API.
- It is a low-frequency tone, not sub-bass. Phone speakers reproduce it poorly, so headphones are recommended.
- It has no physical connection to the black hole image and no proven effect on the body.

## Lore, numbers and philosophy

- 387, 1052, the sequence 002010702080... and the formula P_XVI(t) are symbolic motifs of the fictional canon (Living Codex II, Level XVI, the Ksor'ael dimension). They are not proofs and not scientific claims. The sequence is not binary code and is not used by any program in this repository.
- Riemann hypothesis notation in the project is decorative and is not a proof.
- The idea that a spirit does not belong to its carrier is a philosophical stance, not a theorem. The supporting argument is practical: the same work exists as text, as a shader and as a tone, and remains recognizable in each form.
- The Keeper's Report, the Council of Observers and cycle 387 are fictional. No real person, event or publication is meant.

## Accessibility

- No flashing faster than 3 times per second.
- The site animation respects the system reduced-motion setting.
