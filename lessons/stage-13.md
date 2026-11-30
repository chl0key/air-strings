# Stage 13: capture and export

**Goal:** keep what you play: as a video, as sound, or as separate stems for a music app

**File:** [`index.html`](../index.html), section 28, plus `loop`, `draw` and `drawOverlays` in sections 14 and 15

## Answer to the last question

- A video of you playing needs two streams captured together:
  - **Pictures:** the canvas, frame by frame
  - **Sound:** the end of the sound path, after the limiter, exactly what you hear
- The browser's **MediaRecorder** films both into one file

## What you'll learn

**A separate "film" canvas**
- The video doesn't film the screen
- It films a hidden canvas, 1920×1080 for landscape or 1080×1920 for vertical
- Every frame, the stage is copied onto it, cropped to fill it, centred
- **Only the performance is filmed**
  - The beat lights, looper status, timer and menus are drawn *after* the copy, in `drawOverlays`, so they appear on screen but not in the video
  - The top-bar buttons are part of the page, not the canvas, so they never appear either
- A vertical take keeps only the middle of a wide screen, so dashed guide lines on screen show what's in frame

**Full-quality sound: an audio worklet**
- A **worklet** is a tiny program that runs inside the sound engine itself
- Ours copies every sample that reaches the speakers and sends it to the page in pieces of 128 samples
- At the end of a take, the pieces are joined into one long list of samples per channel
- **The fallback:** some browsers refuse worklets on a page opened straight from a file
  - Then the sound is recorded a second, compressed way and decoded back into samples at the end

**File formats**
- **WAV:** a 44-byte header (16-bit, stereo, samples per second), then every sample as a whole number
  - Exact, and large
- **MP3:** leaves out detail the ear doesn't notice, about 7 times smaller than WAV
  - The encoder, lamejs, is only downloaded the first time you save an MP3
- **MP4 or WebM:** the browser picks
  - Chrome on a Mac can make MP4 with H.264 video and AAC sound, which plays everywhere, QuickTime included

**Stems, rendered offline**
- An **OfflineAudioContext** is a sound engine that renders into memory instead of the speakers, as fast as it can
- For each stem, the app briefly points every sound variable (`audio`, `master`, the reverb, the instrument buses) at an offline engine
  - It books every note of that one part, then points everything straight back
  - All of that happens in one go, before anything else on the page runs, so live playing is never touched
  - Then the offline engine renders
- Each stem is 4 bars plus 2.5 seconds for the last notes to ring out
  - Every stem starts at the same moment, so they line up when dropped at the start of a track
- **Stems:** each beat part that's on, each layer that isn't muted, and a full mix
  - All zipped together with a README listing tempo and key

**A zip file by hand**
- A zip is a list of files, each with a small header (name, size, a CRC-32 checksum), then a directory of them all at the end
- `zipFile` writes one without compression, because WAV barely compresses anyway

**No catch-up burst**
- If the page ever stalls for longer than the look-ahead, the scheduler now skips the missed steps
- Otherwise it would play them all at once

## Read the code in this order

1. Section 28: `startCapture` and `stopCapture`
2. Section 28: `copyToFilm`, then `drawOverlays` in section 15, the reason the video is clean
3. Section 28: `ensureTaps`, the worklet and the fallback
4. Section 28: `wavFile`, then `mp3File`
5. Section 28: `renderOffline` and `exportStems`
6. Section 28: `zipFile`

## Test it

1. Start a beat and record a loop layer
2. Press **Capture**, choose **Video + sound** and **Vertical**, then **Start capturing**
   - Play for a few seconds, inside the dashed frame
3. Press **■ Stop capture** in the top bar
   - The panel opens with your take
4. Press **Save MP4**, then **Save MP3**
5. Press **Export stems**, then open the zip in Finder
   - Drag the WAVs into GarageBand: they line up

## How I tested it

- **Sound only:** a 2-second take made a correct stereo WAV
  - The MP3 was 7 times smaller and decoded back to the same 2 seconds
- **Video:** landscape came out at exactly 1920×1080 and vertical at 1080×1920
  - A frame pulled from the vertical video shows only the string, with no timer or lights
- **Stems:** kick, hats, bass, a guitar layer and the full mix, each exactly 10.5 seconds
  - All contained sound
  - All five rendered in about 2.6 seconds while the beat kept playing
- **Both ways of opening the app:** from a web server, using the worklet, and as a file, using the fallback
- **Earlier stages:** every earlier test still passes
- **Layout:** the top bar still doesn't jump, and wraps cleanly onto two rows on narrow windows

**Can't test from here:**
- That Chrome on your Mac makes MP4 with H.264 and AAC. My test browser only offers VP9 and Opus inside MP4, which QuickTime can't play
- If your MP4 won't open in QuickTime, tell me

## Experiments

- a) Change `FILM_SIZE.vertical` to `[1080, 1350]`, Instagram's 4:5 shape
- b) Change `STEM_BARS = 4` to `8`
- c) In `mp3File`, change `192` (kilobits per second) to `128`, then `320`, and compare file sizes
- d) Move `drawBeatLights()` from `drawOverlays` back into `draw`, and the lights appear in your videos

## Question before Stage 14

- Everything you build vanishes when the page reloads: strings, instruments, beat, layers
- What would the app need to write down to bring a whole setup back in one click?

## Fix after testing: one hover, one save

**What happened**
- Resting a fingertip on **Save WAV** or **Save MP3** saved about 5 copies
- After a hold chooses an option, the panel redraws itself, so labels like **Play/Stop** stay current
  - The redraw makes fresh option objects
  - The app saw your resting finger on a "new" option and started the hold again, every 0.8 seconds
- The same bug would flip a held **Play** between Play and Stop

**What changed**
- After a hold chooses something, that spot is **locked** until the fingertip moves off it (`menu.locks` in `updateMenu`)
- To choose it again, move away and come back
- A second MP3 can't start while one is still being made

**Tested**
- A fingertip resting 5 seconds on **Save WAV** saved once, and moving off and back saved again
- Resting on **Save MP3** saved once
- Resting 5 seconds on **Play** turned the beat on and left it on
- The menu tests from Stages 7 and 8 still pass
