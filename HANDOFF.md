# Handoff: "Open Tab" demo build

**Task type:** single-file front-end build (HTML, CSS, vanilla JS). No backend, no dependencies, one deliverable.

## Read this first

- This is a class project: a 5–7 minute, text-based browser game about when it's okay to use AI in writing.
- **The assignment requires AI to write the code and the student team to write all player-facing text.** Your job is code only. Every word a player reads comes from `game-content.json`, unchanged.
- The team has to submit a decision log of how they used AI, so you keep a `BUILD_LOG.md` as you work.

## Starting state

This folder contains exactly two files:

- `HANDOFF.md` (this file)
- `game-content.json`: characters, scenarios, options, scoring deltas, consequence text, and profile placeholders

## Target state

Two new files in this folder:

1. **`index.html`**: one standalone file with the CSS, the content, and the JS inside it. It opens by double-clicking, works offline, and makes zero network requests.
2. **`BUILD_LOG.md`**: what you did, in the format at the end of this file.

## Forbidden: NEVER do these

- **NEVER edit, reword, shorten, "improve," or fix any text from `game-content.json`.** Embed it exactly, typos included. If text looks wrong, write it under "Content notes for the team" in `BUILD_LOG.md` and leave it.
- **NEVER write profile text or fill in a placeholder.** Strings that start with `[TEAM WRITES` are shown as they are.
- Create no files other than `index.html` and `BUILD_LOG.md` in this folder. Throwaway test scripts go in `/tmp`, never here.
- No frameworks, CDNs, external fonts, images, `package.json`, build steps, analytics, cookies, `localStorage`, or network calls.
- Touch nothing outside this folder.
- Add nothing that isn't in this spec. No timers, sound, accounts, sharing, or option shuffling.

## Stop and ask before

- Installing anything.
- Changing the content schema or the scoring rule.
- Going further if `game-content.json` fails to parse or fails validation (step 1).
- Trying a fourth fix for a bug that has survived three. Stop and report it instead.

## Game flow

Use these five screens, in this order.

1. **Title.** Show `meta.workingTitle`, `meta.subtitle`, `meta.intro`, and a Start button. Put `meta.draftNotice` in a small banner at the top that can be dismissed.
2. **Character select.** Show four cards with `name` and `tagline`. Selecting a card opens its `background`, `pressure` and `complication` (labeled "Background", "Pressure" and "AI complication") and a "Play as {first name}" button.
3. **Scenario** (5 times). Show:
   - the progress line "Scenario n of 5"
   - `title` and `situation`
   - for shared scenarios only, the chosen character's `twists[characterId]` line, set off in its own callout and labeled "For {first name}:"
   - four option buttons labeled A–D, in JSON order

   The run is `sharedScenarios` in array order, then `finales[characterId]`. Hide the meters while the player is choosing.
4. **Consequence** (shown after each choice, with no going back). Show:
   - the chosen option's text
   - "What you gained:" followed by `gained`
   - "What it cost:" followed by `cost`
   - `extra[characterId]`, if that option has one, on its own line under the cost

   Then show the three meters moving to their new totals, and a Next button.
5. **Profile.** Show the profile's `name`, `concept` and `text`. If `text` starts with `[TEAM WRITES`, style it as a placeholder in a dashed box with muted text. Below that, show:
   - the final meters
   - a "Your choices" receipt listing each scenario title and the option the player picked
   - a "Play again" button and a "Play as someone else" button. Both return to character select with the totals reset.

## Scoring

- Totals start at 0 on each axis in `axes`. Each choice adds its `deltas`.
- Meters: one bar per axis, centred on 0, running from −10 to +10. The `negative` label sits on the left and the `positive` label on the right.
- Profile: apply `profileRules` exactly, in a pure function `computeProfile(totals, content)`.
  1. Find the axis with the largest absolute total. Break ties by `tieBreakOrder`.
  2. If that absolute total is below `splitThreshold`, the result is the profile with `axis: null`.
  3. Otherwise, the result is the profile matching that axis and the sign of its total.

## Code requirements

- Embed the content as `<script type="application/json" id="game-content">…</script>` and load it with `JSON.parse(...textContent)`. The embedded object must deep-equal `game-content.json`.
- Put all hardcoded UI words in one `UI_STRINGS` object at the top of the script, so the team can edit them in one place. That covers button labels, "What you gained:", "What it cost:", "Your choices", "Scenario n of 5", "For {first name}:", and the card labels.
- Render with DOM APIs and `textContent`. Never put content strings into `innerHTML`.
- Validate the content on load: every shared scenario has a twist for every character id, every character has a finale, every option has deltas for every axis, and there are 7 profiles including one with `axis: null`. If anything fails, show a readable list of the problems on screen. The team will edit this JSON by hand later.

## Look and feel

- Text first. Content column about 680px max, 18px base font, 1.6 line height, system font stack.
- Light background, dark text, one accent color.
- Works down to 375px wide: full-width option buttons on mobile, tap targets at least 44px tall.
- Keyboard play: keys 1–4 or A–D pick an option, Enter triggers Next, and focus states are visible.
- Options and buttons are real `<button>` elements. Each meter has an `aria-label` that includes its numeric value.
- Transitions are optional, last no more than 200ms, and are turned off under `prefers-reduced-motion`.

## Steps

After each step, print `✅` plus one line saying what you completed.

1. **Read and validate the content.** Report the counts: 4 characters, 4 shared scenarios, 4 finales, 4 options each, 3 axes, 7 profiles.
2. **Build the `index.html` skeleton and CSS.**
3. **Embed the content and write the game logic.**
4. **Run a simulation.** In a throwaway script in `/tmp`, run all 1,024 option combinations for each character through the same `computeProfile` logic. Record the profile counts. All 7 profiles must be reachable for every character. Roughly expect The Split around 25% and The Long Game around 4%.
5. **Smoke-test the page.** Play once as each character (headless browser if one is available; otherwise check the logic in a script and say so). Confirm there are zero console errors and exactly 5 scenarios per run.
6. **Write `BUILD_LOG.md`.**

## Done when every box is true

- [ ] `index.html` opens offline by double-click, with zero network requests and zero console errors.
- [ ] Character select shows all 4 characters with background, pressure and AI complication.
- [ ] Every run is exactly 5 scenarios: the 4 shared ones in order, then the chosen character's finale.
- [ ] Shared scenarios show the chosen character's twist line, and only that character's.
- [ ] Every option shows a gain and a cost. Extras appear only for the character they belong to.
- [ ] The profile shown matches `profileRules` (checked by the simulation).
- [ ] All 7 profiles are reachable for every character.
- [ ] The embedded content deep-equals `game-content.json`.
- [ ] The game is playable at 375px wide and with the keyboard only.
- [ ] "Play again" resets the totals and returns to character select.

## BUILD_LOG.md format

The team copies parts of this into their decision log, so be specific and honest.

```
# Build log: Open Tab demo
Date:
## What was built, step by step
## Decisions made where the spec was silent (and why)
## Problems hit and how they were fixed
## Simulation results (profile counts per character)
## Content notes for the team (text issues noticed, NOT changed)
## How to edit the game text later
```

For the last section, tell the team to edit the text inside the `game-content` script block in `index.html`, keep it valid JSON (double quotes, with any quote inside a string written as `\"`), and reload the page. The validation screen will flag mistakes.
