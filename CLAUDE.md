# Air Strings

An instrument played in the air with a webcam: pinch with both hands to stretch a string, then sweep a fingertip across it. It is built in stages as a way to learn, so teaching matters as much as the result. `README.md` has the stage list and what comes next.

## How to work here
- The owner is not a software engineer. Explain in plain, simple English and define any technical word.
- Short answers, most important thing first. No em dashes.
- For anything with real choices, interview the owner first with multiple-choice questions. Small fix: just do it.
- Ask before deploying, sending, changing live data, deleting, or spending money.
- Test before saying it's done, and say what you didn't test.

## How it runs
- The whole app is `index.html`. There is no build step, nothing to install, and no automated tests.
- The camera only works on a secure (https) page or on `localhost` (a web server on your own computer).
- Test in Chrome or Edge with a real camera, in good light, hands about 40 to 80 cm away. If you could not test with a camera, say so.

## Publishing
**A push to `main` changes the live site**, about a minute later: https://chl0key.github.io/air-strings/ (GitHub Pages, GitHub's free web hosting).

## Working in stages
- One stage at a time. Each finished stage gets a lesson in `lessons/stage-N.md` and a row in the README table. Update the README's "Next step" too.
- DJ mode (stages 20 to 27) is planned in `lessons/dj-mode-plan.md`. Read it before starting one.

## Rules that keep it working
- **Do not copy code from the reference project linked in the README.** It has no license. Match what it does with original code, name and look.
- **Keep the hand tracker pinned at MediaPipe 0.10.14** unless upgrading it is the task. It loads from the internet, as do the hand model and the fonts, so the app needs a connection.
- The MP3 maker (lamejs) loads only when someone saves an MP3. Keep it that way.
- Saved setups live in the visitor's browser (`localStorage`). Changing their format can break setups people already saved.
