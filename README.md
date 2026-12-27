# Ouranios Pharos

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/ouranios-pharos)

*Ouranios* is Greek for "of the heavens". This is the sky sister of the **Pharos** theme: the same two colors, tide-black teal for the surfaces and lamp amber for the ink,
now over a real night sky. The wallpapers are four quarters of the heavens, north, east, south and west, drawn from real astronomy.

![preview.png](preview.png)

## Install

```
omarchy theme install https://github.com/berrimi/omarchy-ouranios-pharos-theme
```

## Palette

| Role | Hex | Contrast vs background | APCA Lc |
| --- | --- | --- | --- |
| background | `#0d1d1e` | | |
| foreground | `#e7cdad` | 11.3:1 | 77 |
| bright_foreground (cursor) | `#f5dfc5` | 13.4:1 | 88 |
| muted (comments) | `#799b9d` | 5.8:1 | 44 |
| accent | `#f3ae51` | 9.1:1 | 65 |
| red / yellow / green / cyan / blue / magenta | see `colors.toml` | 5.5 to 12.5:1 | 42 to 83 |

## Why these choices

- **No pure black, no pure white.** The background sits at OKLCH L 0.22 and the brightest text at 13.4:1 (not 21:1). Max-contrast light-on-dark text causes halation, mostly for people with astigmatism.
- **Luminance does the work.** Reading performance follows luminance contrast, not hue (Legge & Rubin). Text is 10:1 or better, comments and secondary text stay above 5:1.
- **Warm ink on a cool ground.** The eye's lens focuses long wavelengths better than short ones, so warm foreground on a cool background is easier to focus. There is no blue text anywhere: the fovea has very few short-wavelength cones.
- **Blue/yellow axis.** Teal against amber stays distinguishable for protan and deutan colour vision. Every syntax colour pair is at least 0.066 apart in OKLab, including under simulated protan, deutan and tritan vision.
- **Less short-wavelength light.** Amber-tinted text puts far less energy into the blue/cyan range than white text does.

## The night

7 January 2027, 18:24 UTC (20:24 in Alexandria), the night of the **new moon** (0.1% lit, the darkest night of the month). The observer is at 31.2°N, the latitude of the original Pharos of Alexandria.
Everything is where it really is at that moment: about 12,000 stars down to magnitude 6.8 with their real brightness and spectral color, the real constellation lines, the Milky Way laid out from the galactic plane,
the Andromeda Galaxy, the Orion Nebula, the Double Cluster and the Beehive, and the real planets (Jupiter rising low in the east-southeast, Saturn in Cetus, Mars still below the horizon).

**Colors are physics.** Stars keep their real color, squeezed into the theme's two hues: hot blue-white stars are teal (Sirius, Rigel), sun-like stars are cream (Polaris), and cool giants are amber (Betelgeuse).
Brightness is real magnitude, shown as tone and a small cross on the brightest.

| | View | Facing | What is really there |
| --- | --- | --- | --- |
| 1 | **The Lodestar** | north | Polaris (the North Star, at an altitude equal to the latitude) with the Little Bear, Cassiopeia high, the Milky Way rising on the left |
| 2 | **The Hunter Walks the Sea** | east-southeast | Orion (amber Betelgeuse, teal Rigel, the Belt, the Great Nebula), Sirius, Procyon, Gemini, the winter Milky Way, Jupiter just rising at the bottom edge |
| 3 | **The Sea-Beast Sleeps** | south | Cetus the sea monster, the River Eridanus, Fomalhaut low, Saturn at the right edge |
| 4 | **The Winged Horse** | west | The Great Square of Pegasus, Andromeda with its galaxy, Saturn |

## The legend

When the first keeper lit the Pharos he lit it from the Pole Star. The flame never stayed in the tower: it slipped out as a small wisp of light, the lamp-spirit, and every year on the night the Moon hides
it makes the round of the four quarters, waking one guardian in each.

- **The Lodestar.** It rises from the horizon haze to Polaris, the first lamp, which answers with a ring of light, then wanders the Little Bear.
- **The Hunter Walks the Sea.** It crosses to the east, where Orion, son of the sea-god and able to walk on the waves, climbs out of the water beside Jupiter the Wanderer. It traces the Hunter's outline and each star of him flares as it passes.
- **The Sea-Beast Sleeps.** In the south lies Cetus, the monster the sea-god sent against the coast. The wisp passes in silence along the River Eridanus. The Beast never wakes, its outline only breathes. The keepers say that if the light ever fails, it will stir.
- **The Winged Horse.** In the west the wisp runs the Great Square of Pegasus, child of the sea-god, who will carry the light home before dawn, past the chained princess Andromeda.

## How it moves

Nothing runs on a metronome. The loops are 30 seconds long and every moving part has its own random character, so the sky never ticks in unison:

- **Every star is different.** Each one twinkles with its own mix of rhythms, with calm spells and restless spells, stronger near the horizon and for faint stars. The faintest flicker in and out of sight.
- **The whole sky drifts very slowly**, and every star also wanders a fraction of a pixel on its own schedule, like air boiling over a real horizon.
- **The wisp** follows a random route along the real constellation lines at an uneven pace, drifting, darting and hovering, with a trail of fairy dust that falls at its own speed. Each star of the figure flares as it passes. At the end of every loop it rests at its hero star, which answers with a ring of light.
- **Visitors come at random times:** meteors of different brightness and length (one big fireball with a lingering train), a satellite crossing the sky, drifting star-dust, and constellations that stir and fade on their own.

**Intros** are 10 seconds and one story told as a slow turn around the compass. Each intro starts where the last one ended (the Lodestar starts from the west, the Hunter from the north, and so on): the camera pans clockwise to its quarter as the stars come out,
the wisp flies in from the previous quarter, traces its constellation along the real lines, and ends exactly on the first frame of the loop.

Stills are 3840x2160 PNG. Videos are 2560x1440, 24 fps, silent H.264 (BT.709).
`preview.png` is a rendered mock-up, not a screenshot. Replace it with a real one for the theme picker (1800x1012).

## Data and tools

Star catalog and constellation lines: [d3-celestial](https://github.com/ofrohn/d3-celestial) by Olaf Frohn (BSD-3-Clause, stars keyed by Hipparcos number). Planets, moon, sun and sidereal time: [PyEphem](https://rhodesmill.org/pyephem/).

---

Licensed under the [MIT License](LICENSE).
