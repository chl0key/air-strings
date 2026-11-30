# DJ mode plan

**Goal:** turn Air Strings into a DJ setup you play with your hands, for friends in the room

**When:** stages 20 to 27, after the quick wins in stages 15 to 19

**How:** one stage at a time, a lesson per stage, test before moving on

![DJ mode mockup](img/dj-mode-mockup.png)

## Who it's for

- You and friends in the same room
- Friends take turns
  - Whoever steps in front of the camera takes over
- You've dabbled in DJing, so the app helps but doesn't take over

## The core idea

- Two songs you own, blended by hand
- DJ mode is its own mode
  - A switch in the top bar flips between Instrument and DJ

## Songs

**Loading**
- Drag an MP3 or WAV straight onto record 1 or record 2
- A friend at the laptop loads the next song with the mouse while you keep mixing

**Memory**
- Songs stay in this browser between visits
- They live on your laptop only, nothing gets uploaded

**Start point**
- Each song starts on its first beat
- The app finds the first kick drum and skips any silence before it

## Hands

**Two decks**
- Left hand = song 1
- Right hand = song 2

**Volume**
- Hand height sets that song's volume
- Raise a hand to bring its song up, lower it to fade the song out

**Filter**
- Move the same hand sideways to sweep that song's filter
- Left is dark, right is bright

**Hand leaves the camera**
- Its song freezes at the last volume and filter

**Volume zone**
- Volume and filter only respond in the middle of the screen
- Reaching down into the pad strip freezes that hand's volume, so tapping a pad doesn't fade the song

**Play and pause**
- Hold up 1 finger = play or pause song 1
- Hold up 2 fingers = play or pause song 2

**Scratch**
- Pinch on a record to grab it
- Move your hand back and forth to scratch
- Let go and the song keeps playing

## Sync

- A Sync button for each deck, off unless you turn it on
- When on, the app matches that song's tempo to the other one

## Pads

**Layout**
- A strip along the bottom of the screen
- 8 pads at a time, in banks you switch with tabs
- Sync and Bass kill buttons for each deck sit at either end of the strip

**Feel**
- Tap = fires once
- Hold = repeats in time

**Bass kill**
- One pad per deck
- Tap to cut that song's bass, tap again to bring it back

**Banks**

| Bank | Pads |
| --- | --- |
| Horns | Air horn, siren, echo out, riser, drop, vocal chops |
| Scratch | Spinback, baby scratch, chirp, record stop |
| Crowd | Applause, cheer, whistle, shout, laser zap |
| Rhythm | Snare roll, clap roll, cymbal crash, 808 boom, kick stutter |
| Live FX | Beat repeat, reverb wash, flanger, bitcrush, half speed |

- Live FX change the songs that are playing instead of playing a sound

**Sounds**
- Built in and free, made in code or from CC0 recordings, so no credits are needed
- "+ Mic" pad: record your own sound, like a friend shouting "let's go"

## Look: After Hours

- Same plum room as Instrument mode, so it feels like one app
- Deck 1 is amber, deck 2 is coral
- Big records in the top corners, numbered 1 and 2 to match the finger count
- Camera view in the middle, with hand skeletons in each deck's colour
- Volume meters on the side edges, filter tracks along the bottom of the camera view
- A thin waveform strip for both songs above the pads
- Finger hints always shown in the top bar
- A pad lights up in its deck colour when hit

| Role | Colour |
| --- | --- |
| Background | `#1b1524` plum |
| Panels and pads | `#2a2236` |
| Text | `#ece4d6` bone |
| Quiet text | `#a89cb8` |
| Deck 1 | `#f2a541` amber |
| Deck 2 | `#e4572e` coral |

- Type: Bricolage Grotesque, same as now

## Build order

| Stage | What it adds | What you can do after |
| --- | --- | --- |
| 25 | DJ mode switch, drag songs onto records, spinning records, waveform strip, 1 and 2 fingers to play and pause, songs remembered | Play two songs by hand |
| 26 | Hand height = volume, volume zone, freeze when a hand leaves | Your first real blend |
| 27 | Sideways = filter | House-style filter builds |
| 23 | First-beat start, BPM detection, Sync buttons | Blends that stay on beat |
| 24 | Pad strip, bass kill, Horns bank, tap and hold | Air horns at your friends |
| 25 | Scratch, Crowd, Rhythm and Live FX banks | Every pad |
| 26 | Grab the record to scratch | Air scratching |
| 27 | Record your own pads from the mic | Pads in your own voice |

## Quick wins first (stages 15 to 19)

- Each one works in both modes where it can
- Each one can be turned on or off in a settings view, so you choose what's active

| Stage | Idea | Instrument mode | DJ mode |
| --- | --- | --- | --- |
| 15 | Settings view + air pad latch | Set the air pad, let go, it stays while both hands play | The air pad works on the whole mix, so you can latch an echo and keep both hands on the decks |
| 16 | Air pad visuals | Screen dims when the sound darkens, strings leave trails with echo | Screen dims when a deck's filter darkens, records and hands leave trails with echo |
| 17 | Two-hand chords | One hand holds a chord shape, the other strums | Not used: DJ mode has no strings |
| 18 | Colour per family | Each instrument family has its own colour | Each pad bank has its own colour |
| 19 | Share link | Your whole setup in a link you can text | Your DJ settings, pad banks and toggles. Songs stay on your laptop and never go in the link |

## Reuse from stages 9 to 14

- Stage 10 air pad: its filter and echo code is a starting point for the deck filters and echo out
- Stage 11 look-ahead scheduler: the steady clock for Sync, snapping pads to the beat and hold-to-repeat
- Stage 13 recording: can capture a DJ set once DJ mode plays through the same output
- Stage 14 saved setups use localStorage, which is too small for songs
  - Songs need IndexedDB, the browser's bigger local storage

## Maybe later

- Two players side by side, one deck each
- Record a clip of the set (ties into Stage 13)
- A song shelf for the whole night's songs

## Rules to keep

- Songs you drag in are yours, so the app never uploads or shares them
- Built-in sounds must be CC0 or made in code
- Avoid GPL and AGPL code libraries, since they would force the whole page under the same license
