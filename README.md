# Fau's Private Stock

A personal gallery of 30 vinyl records: a shelf of spines that moves like Cover Flow, a timeline from 1967 to 2026, each disc in its real pressing color, and the details of every pressing. English by default, with a switch to Spanish.

**Live site:** https://silver-wolf-labs.github.io/vinyl-collection/

Plain HTML, CSS and JavaScript with no build step.

- `index.html`: the page, its styles and its script
- `data.js`: the records and purchases, in Spanish with an `en` version of each text
- `covers/`: cover art (`covers/s/` holds the small versions)
- `discs/`: the discs, rendered in their pressing color (`queen` and `beach` are made from photos)

To preview it locally:

```bash
python3 -m http.server 8000
```

Cover art comes from Apple Music, Deezer and the Cover Art Archive (*Operation: Doomsday* and *Plastic Beach* are photos of the actual sleeves), and belongs to its respective owners.
