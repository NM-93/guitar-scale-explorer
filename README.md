# Guitar Scale Explorer

An interactive fretboard for learning guitar scales and the chords that live inside them.

**Live site:** https://nm-93.github.io/guitar-scale-explorer/

Pick a key and a scale and see every note mapped across a 21-fret neck. Below it, a separate chord fretboard shows power chords, power octaves, barre chords and "deconstructed" barre chords in the same key, lined up fret for fret with the scale, so you can see that a scale box already contains the chord shapes.

## Why

Most beginner courses start with open chords, which are hard to finger. This project takes a different route that suits rock and blues players:

1. Power chords, which are two fingers and movable anywhere on the neck.
2. The minor pentatonic scale, whose first box already contains those power chords.
3. Barre chords, shown as a power chord plus a small chord on the top strings.
4. More notes on top of the same box shapes: blues, natural minor and harmonic minor, and how they are used in riffs and solos.

## Features

- **Keys and scales:** all 12 keys and 10 scales, including minor and major pentatonic, blues, natural minor, harmonic minor, Phrygian dominant, whole tone and diminished.
- **Interval labels:** notes are labeled by their interval from the root (1, ♭3, 4, 5, ♭7, ...), so a note keeps the same label in every scale. You can switch to note names.
- **Pattern views:**
  - **Full neck:** every note of the scale.
  - **Scale box (1–5):** the five pentatonic box shapes. Box 1 starts on the root on the low E string. Scales with more notes show the box plus their extra notes, for example the ♭5 for blues or the 2 and ♭6 for natural minor.
  - **Single string:** one string at a time.
  - **Position + octave shift:** shows how a shape repeats two strings up, including the extra fret shift across the G and B strings.
- **Chord fretboard:**
  - **Power chord:** root and 5th, two notes.
  - **Power octave:** root and octave, with the string in between muted.
  - **Barre chord:** the full E-shape or A-shape barre. Major or minor follows the scale.
  - **Deconstructed barre:** the barre chord with its bottom three strings (root, 5th, root) removed, leaving the small chord on the top strings.
  - **Root on:** the 6th string (E shape) or the 5th string (A shape).
  - **Box matching:** in box view, the chord board shows the position that sits inside the selected box, or tells you which box it does fit.
- **Mobile layout:** on phones the neck turns vertical, like a chord chart, and box view trims both boards to the frets around the box.

## Running it locally

It is a single static `index.html` with no dependencies and no build step. Open it in a browser:

```sh
open index.html
```

Or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

The site is served by GitHub Pages from the root of the `main` branch. Every push to `main` updates the live site within a minute or two.

## Roadmap

- **Lessons mode:** a guided path from power chords to pentatonic boxes to barre chords. Each lesson sets the key, scale, view and chord, and adds a short explanation.
- **Later lessons:** blues, natural minor and harmonic minor in rock riffs and solos, and progressions such as i–♭VII–♭VI.
- **Sound:** tap a note to hear it, or play a whole scale or chord, using the browser's built-in audio.
- **Install as an app:** add it to a phone's home screen and use it offline.
