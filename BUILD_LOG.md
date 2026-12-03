# Build log: Open Tab demo
Date: 2026-11-23

## What was built, step by step

1. **Read and validate the content.** Parsed `game-content.json` in a throwaway script (in `/tmp`). Counts: 4 characters, 4 shared scenarios, 4 finales, 4 options per scenario and per finale, 3 axes, 7 profiles (1 with `axis: null`). Every shared scenario has a twist for every character, and every option has a numeric delta for every axis. No problems found.
2. **Skeleton and CSS.** One `index.html` with inline CSS: 680px max content column, 18px base font, 1.6 line height, system font stack, light background, one teal accent, 44px+ tap targets, visible focus outlines, and meter transitions of 200ms that are off under `prefers-reduced-motion`.
3. **Content embedded and game logic written.** The raw text of `game-content.json` is pasted unchanged into `<script type="application/json" id="game-content">` and read with `JSON.parse(...textContent)`. The script has a `UI_STRINGS` object at the top, a `validateContent` function, a pure `computeProfile(totals, content)`, and the five screens (title, character select, scenario, consequence, profile). All content is rendered with `textContent` and DOM APIs. `innerHTML` is not used anywhere.
4. **Simulation.** Ran all 1,024 option combinations per character through `computeProfile`, which the script extracted from `index.html` so it tested the real code. It also compared every result against an independently written reference implementation (0 mismatches). See the results below.
5. **Smoke test.** Used headless Google Chrome (already installed on this Mac, nothing installed), driven over the DevTools protocol from a script in `/tmp`, at a 375px-wide viewport. Played once as each of the 4 characters, mixing digit keys, letter keys, mouse clicks and Enter. Per run: 5 scenarios, correct progress line, the right twist and only that character's twist, gain and cost on every consequence, extras only for the right character, meter `aria-label` values equal to the running totals, the profile on screen equal to `computeProfile` of the chosen options, and "Play again" returning to character select. Console errors, warnings and exceptions: 0. Network requests: only the `index.html` file itself. Also checked that a deliberately broken copy (missing twist, invalid JSON) shows the readable problem list.
6. **This log.**

## Decisions made where the spec was silent (and why)

- **Meters are not numerically labelled on screen.** The spec asks for the numeric value in each meter's `aria-label`, not as visible text, so the bars show position only.
- **Draft banner appears on the title screen only.** The spec lists it under the title screen. Once dismissed it stays dismissed until the page is reloaded (kept in memory, no `localStorage`).
- **"Play again" vs "Play as someone else".** The spec says both return to character select with totals reset. "Play again" opens character select with the same student's card already selected, so the details and the Play button are showing. "Play as someone else" opens it with nothing selected. Both start the next run from zeros.
- **Character select heading.** Added one heading, "Choose a student", in `UI_STRINGS.selectHeading` (needed as a focus target and for screen readers). It is not in the JSON. Edit or blank it as the team likes.
- **Consequence screen shows the picked option with its letter** in a bordered box, then "What you gained:", "What it cost:", the optional extra in italics on its own line, then the meters and Next.
- **Meters start at the previous totals and animate to the new ones** on the consequence screen (instant under reduced motion). On the profile screen they are shown static at the final totals. They are not shown while choosing.
- **Page `<title>`** is empty in the HTML and set to `meta.workingTitle` on load, so no game text is hardcoded outside the JSON.
- **Validation goes slightly beyond the four listed checks.** It also checks that required string fields exist and that each scenario has exactly 4 options, that `profileRules` is well formed, and that a profile exists for every axis and pole, so `computeProfile` can never return nothing. The 7-profile and `axis: null` checks are as specified.
- **Tie-breaking.** The first axis in `tieBreakOrder` wins ties (strictly-greater comparison while walking that order). A top total of exactly 0 gives The Split, which only matters if `splitThreshold` is ever set to 0.
- **Focus management.** On each screen change focus moves to the heading (or the chosen-option box), so Enter works for Next and screen readers announce the new screen. Held-down keys (auto-repeat) are ignored so one Enter cannot skip several screens.
- **The folder is not empty.** It contains other unrelated uploads (screenshots and small text files) and the two spec files carry a timestamp prefix (`20261123-142348-`). They were not touched, renamed or copied. Only `index.html` and `BUILD_LOG.md` were created.

## Problems hit and how they were fixed

- None needed a fix. No bug survived even one attempt, so nothing hit the three-attempt stop condition.
- No stop condition was triggered, nothing was installed, and nothing outside this folder was touched (test scripts, a Chrome temp profile and screenshots live in `/tmp/opentab`).

## Simulation results (profile counts per character)

All 1,024 combinations per character. All 7 profiles were reachable for every character.

| Character | Author | Producer | Open Book | Bulletproof | Triage | Long Game | Split |
|---|---|---|---|---|---|---|---|
| Inez | 284 | 60 | 117 | 173 | 116 | 44 | 230 |
| Kendall | 201 | 127 | 119 | 207 | 77 | 38 | 255 |
| Danny | 195 | 139 | 148 | 161 | 87 | 41 | 253 |
| Claire | 236 | 70 | 62 | 318 | 40 | 52 | 246 |

The Split is 22.5% to 24.9% (expected about 25%). The Long Game is 3.7% to 5.1% (expected about 4%).

Balance observation (not changed): Claire lands on The Bulletproof in about 31% of runs and on The Triage in about 4%. The Author is the most common outcome for the other three. If the team wants even spread, the deltas are the place to look.

## Content notes for the team (text issues noticed, NOT changed)

- All 7 profile `text` fields are still `[TEAM WRITES THIS PROFILE]`. They display as a dashed placeholder box, as the spec requires.
- `meta.draftNotice` says the text is placeholder text written by Claude and will be rewritten before the final build. It is shown as-is in the banner.
- The Split's concept reads "Chose differently every time." By the scoring rule, The Split means no axis reached a total of 3 or more in either direction. A player can get it by choosing fairly consistently on a balanced mix of options, so the wording and the rule do not exactly match.
- Intro says "five writing decisions in about six minutes" while the spec says 5 to 7 minutes. Consistent enough, noted only so the team checks it against real play time.
- Straight quotes are used throughout (for example `"humanizer"`, `"Per athletic department policy."`). The text was shown exactly as written.
- Kendall's "Brainstorming Only" twist says she is away at a tournament Tuesday and Wednesday, while the scenario says the paper is due Wednesday. Worth a check that the team intends the paper to be due while she is away.
- The Inez finale says the thesis show opens "in five weeks" and the background says it opens in April. Fine if the game is set in March, which the text never says.

## How to edit the game text later

Open `index.html` in a text editor and edit the text inside the `<script type="application/json" id="game-content">` block (the large block of JSON near the top of the file). Keep it valid JSON: use double quotes around every string, and write any double quote inside a string as `\"`. Do not leave a trailing comma after the last item in a list or object. Save and reload the page in the browser. If you made a mistake, the page shows a list of the problems on screen instead of the game, and it tells you which scenario, character or option is affected. Button labels and other interface words ("What you gained:", "Your choices", and so on) are in the `UI_STRINGS` object at the top of the second `<script>` block.

## v2 (Open Tab, Phases 4-7): in progress

### New text for the team to review
New interface labels, all in `ui` (index.html embedded JSON and game-content.json). Existing text is unchanged. Placeholders in braces are filled in by the game.

- `pressureLabel`: "Pressure"
- `skipHint`: "Click, Space or Enter to show all the text"
- `holdConfirmHint`: "Press again to confirm"
- `liveConsequence`: "You chose {letter}. What you gained: {gained} What it cost: {cost}"
- `radarLabel`: "Where you leaned"
- `whatIfHint`: "Pick a day to see how a different choice would have read"
- `whatIfPick`: "Swap to {letter}"
- `whatIfBanner`: "What if"
- `backToReal`: "Back to my real result" (the user's wording)
- `foundStamp`: "Found"
- `foundCount`: "{n} of {total} found"
- `copyResult`: "Copy my result"
- `copied`: "Copied!"
- `copyFailed`: "Couldn't copy" (not in the original request, flagged as new)
- `shareUrl`: "ai-world-game.vercel.app"
- `shareTemplate`: "{title} · {name} · {profile} · {letters} · {url}"
- `messageNow`: "now" (timestamp on the text-message twist bubble, added in step 3)
- `meterChip`: "+{n} {pole}" (the chip that floats to a meter in the consequence reveal, e.g. "+2 Make it yours"; {pole} is the existing axis pole name the choice leaned toward, {n} the size of the move)
- `soundTurnOn`: "Turn sound on" and `soundTurnOff`: "Turn sound off" (the sound button's accessible name, which says what pressing it will do; the visible "Sound: on" / "Sound: off" text is unchanged)
- `cardFaceDown`: "Face-down card {n} of {total}" (the accessible name of a face-down card in the all-profiles grid on the profile screen, before it is turned over; it has no visible text)
