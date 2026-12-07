# Scarelet Bridge by Ahssyyy

Scarelet Bridge is my NVIDIA test fork of LARP, with v1.1.12 as my gameplay test baseline. I use the same story save to compare how each build handles walking, camera turns and traffic.

## Test system

| Component | Configuration |
|---|---|
| CPU | AMD Ryzen 9 9950X3D |
| GPU | NVIDIA GeForce RTX 5070 Ti, 16 GB |
| Memory | 32 GB DDR5-6400 |
| Motherboard | MSI MAG B650 Tomahawk WiFi |
| Display | AOC 27-inch 2560 × 1440 OLED, 240 Hz |
| OS | Windows 11 |

## Gameplay results

On my PC, steady gameplay ran at 24–30 rendered FPS. With NVIDIA DLSS Frame Generation set to 2×, I saw output reach 60 FPS. These are my observations from gameplay. The output figure includes generated frames. The monitor resolution above describes my display; the game's internal rendering resolution can vary with settings.

## Challenges

- **Frame pacing.** Traffic could move smoothly while I stood still, yet walking or panning the camera could cause a pause. In an earlier CNF comparison run, the overlay showed 27 rendered FPS and 54 FPS with frame generation, but also recorded a 3.26-second frame. For comparisons I repeat the same camera pan and track the longest frame alongside FPS.
- **Frame generation.** Selecting 2× in the settings was only the first step. I checked that the runtime loaded NVIDIA's DLSS-G model and compared the two FPS counters during gameplay.
- **Saves and shader caches.** I kept a separate copy of the story save and its matching storage for each build. I started this comparison with a fresh shader cache and repeated the route after warm-up.
- **Output resolution.** Forcing 1440p caused a startup breakpoint on an earlier build. I used the title's default output setting for the comparison.

## Credits

I was honoured to work on Scarelet Bridge as a solo project. My contribution here is the fork, testing and documentation. Thank you to the upstream compatibility-layer contributors, to Cyber Leek for the game, and to Rockstar Games for creating it.

Scarelet Bridge testing notes and documentation © 2026 Ahssyyy. Documentation revised 7 December 2026. The project uses [GPL-3.0-or-later](LICENSE); existing source notices identify the rights holders for upstream code. Game files and personal saves stay on the player's PC.

[Upstream v1.1.12 release](https://github.com/larpcity/larp/releases/tag/v1.1.12)
