# Ouranios Pharos

A two-colour Omarchy 4.6 theme built for eye comfort and code readability.
**Tide-black teal** for the surfaces, **lamp amber** for the ink. Every colour in `colors.toml`
(and every pixel of the wallpapers) is one of those two hues, within 2.1° (OKLCH), varying only in lightness and chroma.

## Install

```
omarchy theme install https://github.com/berrimi/omarchy-ouranios-pharos-theme
```

## Palette

| Role                                         | Hex               | Contrast vs background | APCA Lc  |
| -------------------------------------------- | ----------------- | ---------------------- | -------- |
| background                                   | `#0d1d1e`         |                        |          |
| foreground                                   | `#e7cdad`         | 11.3:1                 | 77       |
| bright_foreground (cursor)                   | `#f5dfc5`         | 13.4:1                 | 88       |
| muted (comments)                             | `#799b9d`         | 5.8:1                  | 44       |
| accent                                       | `#f3ae51`         | 9.1:1                  | 65       |
| red / yellow / green / cyan / blue / magenta | see `colors.toml` | 5.5 to 12.5:1          | 42 to 83 |

## Why these choices

- **No pure black, no pure white.** The background sits at OKLCH L 0.22 and the brightest text at 13.4:1 (not 21:1). Max-contrast light-on-dark text causes halation, mostly for people with astigmatism.
- **Luminance does the work.** Reading performance follows luminance contrast, not hue (Legge & Rubin). Text is 10:1 or better, comments and secondary text stay above 5:1.
- **Warm ink on a cool ground.** The eye's lens focuses long wavelengths better than short ones, so warm foreground on a cool background is easier to focus. There is no blue text anywhere: the fovea has very few short-wavelength cones.
- **Blue/yellow axis.** Teal against amber stays distinguishable for protan and deutan colour vision. Every syntax colour pair is at least 0.066 apart in OKLab, including under simulated protan, deutan and tritan vision.
- **Less short-wavelength light.** Amber-tinted text puts far less energy into the blue/cyan range than white text does.

## Story: The Keeper's Sky

The four wallpapers are the four quarters of the heavens, north, east, south and west,
all at **one real instant** and seen in a continuous turn around the compass.

**The night.** 21 December 2026, 19:30 UTC (21:30 in Alexandria), two hours before the winter solstice (20:50 UTC), the longest night of the year.
The observer is at 31.2°N, the latitude of the original Pharos of Alexandria. Everything is where it really is at that moment: about 1,500 stars with their real
brightness and color, the real constellation lines, and the real planets. The moon is 92% full (full moon is 24 December) and stands almost overhead, above every frame,
so it washes out the faintest stars and only stars down to about magnitude 5 are drawn.

**Colors are physics.** Stars keep their real spectral color, squeezed into the theme's two hues: hot blue-white stars are teal (Sirius, Rigel),
sun-like stars are cream (Polaris), and cool giants are amber (Betelgeuse). Brightness is real magnitude, shown as tone and a small cross on the brightest.

|     | View                         | Facing         | What is really there                                                                                                                                                                                               |
| --- | ---------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 5   | **The Lodestar**             | north          | Polaris (the North Star, at an altitude equal to the latitude) with the Little Bear around it, Cassiopeia high, the Big Dipper climbing at the edge. The Ursid meteors (peak 22 December) radiate from near Kochab |
| 6   | **The Hunter Walks the Sea** | east-southeast | Orion (amber Betelgeuse, teal Rigel, the Belt), Sirius and Procyon, Gemini, and Jupiter just rising at the bottom edge                                                                                             |
| 7   | **The Sea-Beast Sleeps**     | south          | Cetus the sea monster, the River Eridanus, Fomalhaut low, Saturn at the right edge                                                                                                                                 |
| 8   | **The Winged Horse**         | west           | The Great Square of Pegasus, Andromeda with the Andromeda Galaxy as a faint smear, Saturn                                                                                                                          |

**The legend.** When the first keeper lit the Pharos he lit it from the Pole Star. The flame never stayed in the tower: it slipped out as a small
wisp of light, the lamp-spirit, and every year on the longest night it makes the round of the four quarters, waking one guardian in each.

- **The Lodestar.** It rises from the horizon haze to Polaris, the first lamp, which answers with a ring of light, and it circles the Little Bear.
- **The Hunter Walks the Sea.** It crosses to the east, where Orion, son of the sea-god and able to walk on the waves, climbs out of the water beside Jupiter, the Wanderer (_planet_ means wanderer). It traces the Hunter's outline and each star of him flares as it passes.
- **The Sea-Beast Sleeps.** In the south lies Cetus, the monster the sea-god sent against the coast. The wisp passes in silence along the River Eridanus; the Beast never wakes, its outline only breathes. The keepers say that if the light ever fails, it will stir.
- **The Winged Horse.** In the west the wisp runs the Great Square of Pegasus, child of the sea-god, who will carry the light home before dawn, past the chained princess Andromeda.

**Intros are one story told as a slow turn around the compass.** Each intro starts where the last one ended (the Lodestar starts from the west, the Hunter from the north, and so on),
the camera pans clockwise to its quarter as the stars come out brightest-first, the wisp flies in from the previous quarter, traces its constellation along the real lines (waking the figure as it goes),
and settles on its first star exactly as the still begins.
**Loops** show only what is alive in that quarter: the wisp patrolling its figure with a glowing trail and fairy dust, each star flaring as it passes, the hero star's ring of light, twinkling (stronger near the horizon),
meteors (the Ursids radiate from the north), a satellite crossing the south, drifting star-dust, and the sleeping Beast breathing.
