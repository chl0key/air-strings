# Stage 14: setups

**Goal:** start from a ready-made layout, and save everything you've built to bring back later

**File:** [`index.html`](../index.html), section 29

## Answer to the last question

- To bring a setup back, the app writes down everything that makes it yours:
  - **Each string:** where its pegs are, plus its instrument, key, scale, notes or chords, and octave
  - **The top bar:** key, scale, mode and follow chords
  - **The beat:** pattern, tempo and which parts are on
  - **The looper:** loop length, snap, and every recorded layer, event by event
- All of that is saved as **JSON**

## What you'll learn

**JSON**
- JavaScript Object Notation: lists `[ ]` and labelled values `{ "name": value }`, written as plain text
- `JSON.stringify` turns the app's data into text, and `JSON.parse` turns text back into data
- Any program can read it, so a setup file is easy to inspect or edit by hand

**Positions as fractions**
- Pegs are stored as fractions of the window, from 0 to 1, not pixels
- A setup saved on a big screen fits a small one

**Two places to keep a setup**
- **The browser's `localStorage`:** a small store that survives reloads, but stays on this computer and this browser
  - Up to 20 setups
  - Reading and writing are wrapped in `try`, because some browsers block it, such as in private windows
- **A file:** the same JSON, downloaded
  - Send it to someone, or move it to another computer

**Never trust a file**
- A setup file could come from anywhere, and anyone can type anything into one
- So `applySetup` checks every value before using it:
  - Instrument, scale and pattern names must exist in the app's own tables
  - The check uses `hasOwnProperty`, so sneaky names like `__proto__` or `constructor` don't slip through
  - Numbers are clamped to sensible ranges: tempo 50 to 180, key 0 to 11, octave −1 to 1
  - Lists are capped: 12 strings, 6 layers, 2,000 events per layer, 6 notes per chord
  - Anything that fails a check is dropped or replaced with a safe default
- I tested it with a deliberately hostile file:
  - 500 strings were capped at 12
  - Fake instruments became guitar
  - `constructor` as a pattern was refused
  - A tempo of 1 billion became 180
  - 50 layers were capped at 6
  - A fake "Cowbell" drum and out-of-range notes were dropped

**Undo load**
- Before any load, the app takes a snapshot of what you had
- **Undo load** brings it back

**Opening a file needs a real click**
- Browsers only open a file chooser right after a real click or key press, so a page can't snoop on your files
- A hand hold doesn't count, so **Load from file** is mouse only, and it says so if a hand tries
- Menu options react the moment the mouse button goes down, so this option waits for the full click to finish before opening the chooser

## Read the code in this order

1. Section 29: `snapshot`, what gets written down
2. Section 29: `applySetup`, what gets checked on the way back in
3. Section 29: `has`, `num` and `int`, the three small checkers
4. Section 29: `STARTERS` and `starterSetup`
5. Section 29: `storedSetups`, `storeSetups`, `setupToFile`, `setupFromFile`

## Test it

1. Press **Setups** and try each ready-made layout
2. Change some instruments, start a beat and record a loop layer
3. Press **Save this setup**
4. Reload the page: everything's gone
5. Press **Setups**, then **Load** next to your setup: everything's back, loop included
6. Press **Save to file**, then open the downloaded `.json` in TextEdit to see what a setup looks like

## How I tested it

- **All 6 layouts** loaded with the right instruments, key, scale, beat and parts
- **A setup built from the Arabic layout**, with an octave change, a chords string, follow chords and a recorded layer, saved in the browser
  - After a page reload, it came back **identical**, value for value
  - Through a file, it also came back identical
  - The loaded layer played straight away
- **Undo load** restored the previous setup after loading a layout over it
- **The hostile file** was cleaned up as described above
- **A file that isn't JSON** got the message "That file couldn't be read as a setup"
- **A hand hold on Load from file**, with no recent click, didn't open the chooser and showed "Opening a file needs a mouse click"
- **Earlier stages:** every earlier test still passes, and the top bar still doesn't jump with the new **Setups** button

## Experiments

- a) Save a setup to a file, open it in TextEdit, change `"inst": "guitar"` to `"inst": "sitar"`, save it, and load it back
- b) Add your own layout to `STARTERS`
  - Copy one of the six, then change the names and positions
- c) Change `MAX_SAVED = 20` to `3`, save four setups, and see which one goes

## What's next

- Stages 1 to 14 cover everything in his Music Maker
- Stage 15 onward is yours: your own additions
