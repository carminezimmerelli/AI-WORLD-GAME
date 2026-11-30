# Handoff: put the profile text into the game

**Task type:** a small content edit to an existing single-file build. Only the 7 profile `text` fields change, plus the build log.

## Context

- The demo is built and working: `index.html` in this folder.
- Every one of the 7 end profiles currently shows `[TEAM WRITES THIS PROFILE]`.
- The team's profile text is in `PROFILES.md`. Your job is to copy it into the game exactly.

## Starting state

This folder contains `index.html`, `game-content.json`, `BUILD_LOG.md`, `HANDOFF.md` (the original build spec), `PROFILES.md`, and this file.

## Target state

- In `index.html`, inside the embedded JSON block (`<script type="application/json" id="game-content">`), each profile's `text` field equals the text under its heading in `PROFILES.md`.
- `game-content.json` has the identical change. The two must deep-equal.
- `BUILD_LOG.md` has a new dated entry.

## How to read PROFILES.md

- Ignore everything above the first `##` heading.
- Each profile starts with a heading of the form `## <Name> [<id>]`. The id in brackets matches `profiles[].id` in the JSON: `author`, `producer`, `openbook`, `bulletproof`, `triage`, `longgame`, `split`.
- The `Status:` line under each heading is metadata. Never put it in the game.
- A profile's text is everything after its `Status:` line, up to the next `##` heading.
  - Trim blank lines at the start and end.
  - Join lines that wrap inside a paragraph with a single space.
  - Store a blank line between paragraphs as `\n\n`.

## Forbidden: NEVER do these

- **NEVER reword, fix, shorten, or "improve" the profile text.** Copy it exactly, punctuation and typos included. If something looks off, write it under "Content notes for the team" in `BUILD_LOG.md` and leave it.
- Change nothing in the JSON except the 7 `text` fields. Names, concepts, scenarios, deltas and rules stay as they are.
- Make no code changes, with one exception. If any profile text contains `\n\n`, update the profile screen so each paragraph renders as its own `<p>`, still using `textContent` and never `innerHTML`.
- Create no new files, and touch nothing outside this folder.

## Stop and ask before

- Applying anything, if `PROFILES.md` is missing one of the 7 ids, contains an id the JSON doesn't have, or has a profile with empty text.
- Making any code change beyond the paragraph exception.
- Starting at all, if the embedded JSON in `index.html` and `game-content.json` don't already match. Report the differences.

## Steps

After each step, print `✅` plus one line saying what you completed.

1. **Parse `PROFILES.md`.** Report the 7 ids found, each one's `Status:` value, and each one's word count.
2. **Check the starting files.** Confirm the embedded JSON and `game-content.json` deep-equal.
3. **Replace the text.** Update the 7 `text` fields in both places and keep both files valid JSON (write any quote inside a string as `\"`).
4. **Verify.**
   - Reparse both files and confirm they deep-equal.
   - Confirm each `text` matches `PROFILES.md` exactly.
   - Render each of the 7 profile screens: use a headless browser if one is available, feeding totals that select each profile into `computeProfile`; otherwise check in a script and say so. Confirm the `[TEAM WRITES` placeholder box no longer appears and there are zero console errors.
5. **Add a `BUILD_LOG.md` entry** covering:
   - the date and what changed
   - which profiles were still marked `DRAFT (Claude)` and which were marked `TEAM` when you applied them
   - any content notes

## Done when every box is true

- [ ] All 7 profile screens show the text from `PROFILES.md`, exactly.
- [ ] No profile screen shows the placeholder box.
- [ ] The embedded JSON in `index.html` and `game-content.json` deep-equal.
- [ ] A diff shows nothing changed except the 7 `text` fields (plus the paragraph renderer, if it was needed).
- [ ] `BUILD_LOG.md` has the new entry.
