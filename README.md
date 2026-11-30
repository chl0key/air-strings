# Air Strings

**Status:** 🛠 in progress
**Started:** 2026-11-22

## What is it?

An instrument you play in the air with a webcam.
Pinch with both hands and pull them apart to stretch a string, then sweep a fingertip across it to play it.

## Why?

To learn how hand tracking and browser sound work by building one step by step, with Claude teaching each stage.
Goal: everything Hashem Al-Ghaili's Music Maker does, then my own additions on top.
His repo has no license, so this matches what it does, in my own code, name and look.

## Next step

Test Stage 14: try each ready-made layout, save a setup with a loop, reload, load it back.
Then Stage 15: the settings view and air pad latch.
Stages 15 to 19 are quick wins that also work in DJ mode. DJ mode follows as stages 20 to 27, planned in [dj-mode-plan.md](lessons/dj-mode-plan.md).

## Stages

| Stage | What it adds | Lesson |
| ----- | ------------ | ------ |
| 1 | Camera on, dots on your fingertips | [stage-1.md](lessons/stage-1.md) |
| 2 | Detect a pinch | [stage-2.md](lessons/stage-2.md) |
| 3 | One string that beeps when a fingertip crosses it | [stage-3.md](lessons/stage-3.md) |
| 4 | Precise pinch, pinch jobs, make, drag and delete strings | [stage-4.md](lessons/stage-4.md) |
| 5 | Notes and scales along each string, longer strings hold more notes, chord mode | [stage-5.md](lessons/stage-5.md) |
| 6 | Real string sound (Karplus-Strong) and reverb | [stage-6.md](lessons/stage-6.md) |
| 7 | The string menu: scale, key, notes or chords, octave, by pinching or hovering | [stage-7.md](lessons/stage-7.md) |
| 8 | All 24 instruments, drums included, chosen from the string menu | [stage-8.md](lessons/stage-8.md) |
| 9 | Hold to sustain or roll, pinch-and-pull to bend the pitch | [stage-9.md](lessons/stage-9.md) |
| 10 | Air pad: one-hand pinch and drag sweeps the filter and echo | [stage-10.md](lessons/stage-10.md) |
| 11 | Beats: 6 patterns, one part at a time, on a steady clock | [stage-11.md](lessons/stage-11.md) |
| 12 | Looper layers, snap to the grid, "follow chords" | [stage-12.md](lessons/stage-12.md) |
| 13 | Recording: video or sound, MP4/WebM, MP3, WAV, stems | [stage-13.md](lessons/stage-13.md) |
| 14 | Saved setups and ready-made layouts | [stage-14.md](lessons/stage-14.md) |
| 15 | Settings view: turn each extra on or off, plus air pad latch | - |
| 16 | Air pad visuals: dim when darker, trails when there's echo | - |
| 17 | Two-hand chords: one hand holds a chord shape, the other strums | - |
| 18 | Colour per instrument family | - |
| 19 | Share link: a setup packed into a URL | - |
| 20 | DJ mode: switch, drag songs onto records, 1 and 2 fingers to play | [dj-mode-plan.md](lessons/dj-mode-plan.md) |
| 21 | DJ mode: hand height = volume | - |
| 22 | DJ mode: sideways = filter | - |
| 23 | DJ mode: first-beat start, BPM, Sync | - |
| 24 | DJ mode: pad strip, bass kill, Horns bank | - |
| 25 | DJ mode: Scratch, Crowd, Rhythm, Live FX banks | - |
| 26 | DJ mode: grab the record to scratch | - |
| 27 | DJ mode: record your own pads | - |
| 28+ | My additions | - |

## Notes

- Live at https://chl0key.github.io/air-strings/ (GitHub Pages, from `main`)
- Each stage is pushed straight to `main` and goes live about a minute later
- Reference: https://github.com/Hashem-Al-Ghaili/music-maker
- Needs Chrome or Edge, good light, and hands about 40-80 cm from the camera
- Hand tracking: MediaPipe Hand Landmarker 0.10.14, loaded from a CDN
- One HTML file, no build step
- MP3 export uses lamejs 1.2.1 (LGPL-3.0), loaded from a CDN only when you save an MP3
- The ♭ and ♯ signs come from a tiny embedded cut of Noto Sans Symbols (SIL Open Font License)
