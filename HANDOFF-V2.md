# Handoff: Open Tab v2, the visual and interactive upgrade

**Task type:** a large front-end upgrade to an existing single-file game (HTML, CSS, vanilla JS, inline SVG, canvas). No backend and no libraries. Run it in phases, with one human checkpoint.

## The five rules that override everything below

1. **It stays one standalone `index.html`.** It works offline by double-click, makes zero network requests, and uses no CDNs, frameworks, libraries, external fonts or image files. Every piece of art is inline SVG, CSS or canvas drawn in code. *This is a class requirement.*
2. **Text stays the star.** It's a text-based game about writing. Effects frame the words and never compete with them. All text stays real, selectable DOM text with contrast of 4.5:1 or better.
3. **NEVER reword, shorten or "improve" any player-facing text,** whether it comes from the existing embedded content or from `content-additions.json`. The class requires the student team to write the text. Anything that reads wrong goes under "Content notes for the team" in `BUILD_LOG.md` and stays as it is.
4. **A full playthrough must still fit in 5–7 minutes.** Animations never make the player wait more than about 3 seconds per scenario beyond reading time, and everything slow can be skipped.
5. **The scoring logic does not change.** `computeProfile`, the deltas and `profileRules` stay identical. This is a presentation upgrade.

This file supersedes the "no sound" and "no extra features" rules in the original `HANDOFF.md`, and only for the features listed here.

## Starting state

The folder contains:

- `index.html`: the working v1 game, with its content embedded as `<script type="application/json" id="game-content">`
- `game-content.json`
- `BUILD_LOG.md`
- `HANDOFF.md`
- possibly `PROFILES.md` and `HANDOFF-PROFILES.md`
- `content-additions.json`: new v2 fields
- `HANDOFF-V2.md` (this file)

## Target state

- `index.html` is upgraded in place to v2.
- `backup/index-v1.html` holds an untouched copy of v1. Make it first.
- `game-content.json` has the additions merged in, deep-equal to the embedded block.
- `BUILD_LOG.md` has a v2 entry.

## Forbidden: NEVER do these

- Change or remove any existing string in the content, including profile text the team may already have filled in.
- Add libraries, `<link>` or `<script src>` tags, web fonts, `fetch` calls, analytics, cookies or `localStorage`.
- Use `innerHTML` with content strings. Render with `textContent`.
- Draw or copy any real person, brand, logo or existing character. The four portraits are original illustrations of fictional people.
- Add features this file doesn't list, such as accounts, sharing, leaderboards, timers that force a choice, or an "undo choice" button.
- Touch anything outside this folder.

## Stop and ask before

- **At the checkpoint after Phase 3.** Always stop there.
- If merging `content-additions.json` hits an id that doesn't exist in the content, or would overwrite an existing value.
- If the embedded JSON and `game-content.json` don't match when you start.
- If the file would grow past 450 KB.
- Trying a fourth fix for a bug that has survived three. Stop and report it.

## The design concept

The title is *Open Tab*, so the whole interface is framed as a browser window late at night.

- **Tab strip.** A tab strip runs across the top of every screen. It shows one tab per scenario as a progress bar (past tabs dimmed, the current tab active, future tabs ghosted), and one more tab, `ui.aiTabLabel`, that is always there and pulses softly the whole game.
- **The AI tab does nothing.** Clicking it only shows the tooltip `ui.aiTabTooltip`. It's the temptation that never closes.
- **Each character is a world.** The colors, backdrop, particles, portrait and how their twist line is styled all change with the character, using `themes[characterId]`. The title screen uses `themes.title`.

## Phases

After each step, print `✅` plus one line saying what you completed.

### Phase 0: Back up and read

- Create `backup/index-v1.html`.
- Read all the content and confirm the embedded JSON deep-equals `game-content.json`.
- Report the counts.

### Phase 1: Merge the content

- Merge `content-additions.json` into the content object, under the same keys: `ui`, `themes`, `characters[id]` extra fields, `scenes`, `moods`.
- Skip any key that starts with `_`.
- Store `characters` fields on each matching character object, and keep `scenes` and `moods` as top-level maps keyed by scenario id.
- Never overwrite an existing key.
- Update both the embedded block and `game-content.json`, and keep them deep-equal.
- Extend the load-time validator so it checks the new fields:
  - every character has a theme, year, quote, 3 details, hud, twistStyle and portrait
  - every scenario has a scene, with a place for every character that can reach it
  - every option has a mood

### Phase 2: Theme system, title screen and transitions

**Theming**
- Turn `themes[...]` into CSS custom properties (`--bg`, `--bg2`, `--accent`, `--accent2`, `--ink`) set on `<body data-theme>`.
- Switch themes with a 600ms color crossfade.

**Title screen**
- A night desk scene in layered SVG: a laptop silhouette whose screen glows `accent`, the tab strip floating above it, and slow dust particles.
- "Open Tab" set large with a soft glow and a subtle chromatic offset on load.
- `meta.subtitle`, `meta.intro`, the Start button, the sound toggle and the dismissible draft banner.

**Screen transitions**
- A 3D "page turn" between screens: the outgoing screen rotates away on the Y axis (`perspective: 1400px`) while the incoming one rotates in, taking about 450ms.
- Under `prefers-reduced-motion`, use a 150ms fade instead.

### Phase 3: Portraits and character select

**Portraits** (the riskiest piece; this is what the checkpoint reviews)
- Four original inline-SVG portraits in a flat, geometric editorial-illustration style, shown from the shoulders up on a 240×280 viewBox.
- They share one rig: head, neck, shoulders, hair, clothing, accessory. Each character's look comes from `characters[id].portrait`.
- Use 2–3 flat tones per material with simple shapes. No photorealism, no gradients on skin.
- Expressions are made by swapping the brow, eye and mouth paths:
  - `neutral`
  - `relieved`: soft brows, small smile
  - `determined`: level brows angled slightly down, closed firm mouth
  - `uneasy`: one brow up, eyes glancing sideways, wavering mouth
  - `tense`: brows pinched up, tight flat mouth
- Idle life: blink every 3–6 seconds, a slow breathing scale of about 1.5% on the shoulders, and a gentle head-tilt toward the cursor (6° at most). Reduced motion turns this off except the blink.
- Portraits are decorative (`aria-hidden="true"`). The character's name and text carry the meaning.

**Character select: a 3D carousel**
- Four cards sit on a ring (`rotateY` in 90° steps, `translateZ` around 380px).
- It rotates by drag or swipe, the arrow keys, or the on-screen arrows, and snaps to the nearest card.
- Each front face shows the portrait, `name`, `year`, `quote`, and a mini-HUD (`hud.label` and `hud.value`) in that character's theme colors. The page background crossfades to the theme of the card facing front.
- Clicking or pressing Enter on the front card flips it 180°. The back shows `background`, `pressure`, `complication`, the 3 `details` as small item tags, and the "Play as {first name}" button.
- Under 640px wide, swap the ring for a horizontal swipe deck that still flips.

**CHECKPOINT. Stop here.** Tell the user: "Open index.html and look at the title screen, the portraits and the character carousel. Reply 'continue' or tell me what to change." Do not start Phase 4 until they reply.

### Phase 4: The scenario stage

**Backdrop**
- Three or four parallax layers per `themes[id].backdrop`, built in SVG or CSS and seeded so they render the same every time. They shift with the pointer (and device tilt where it's available without a permission prompt), with layers moving 2–12px apart.
  - `print-studio`: an indigo halftone field, a line of hanging prints swaying slightly, vermilion ink splatters in front.
  - `night-stadium`: a navy sky with floodlight beams, field lines on a plane tilted back in 3D, turf flecks drifting.
  - `auto-shop`: a corrugated steel wall, a pegboard of tool silhouettes, a warm sodium-light glow.
  - `library`: shelves of book spines in varied heights, a desk-lamp cone of light, faint drifting paper.
- Keep the backdrop at about 35% intensity behind the text panel.

**Layout**
- Desktop: a portrait panel on the left and a text panel on the right.
- Under 900px: the portrait shrinks to a bar across the top, with the text panel below.

**Portrait panel**
- The portrait in its `neutral` expression.
- A scene chip showing `scenes[sid].time` and `scenes[sid].place[characterId]`.
- The HUD (`hud.label` and `hud.value`).
- A "pressure" gauge that rises with each scenario (20%, 35%, 50%, 70%, 90%) and glows more as it climbs. It's purely cosmetic.

**Text panel**
- "Scenario n of 5", then the `title`.
- `situation`, revealed with a typewriter effect at about 80 characters per second. A click, Space or Enter shows it all at once; reduced motion shows it instantly.
- On shared scenarios, the twist line, styled by `twistStyle`:
  - `stamp`: an ink-stamp label, slightly rotated, in vermilion
  - `text-message`: an iMessage-style bubble with a "now" timestamp. Make it generic, with no Apple branding.
  - `work-order`: a carbon-copy work-order slip in a monospace font
  - `margin-note`: a handwritten-style note in the margin using the cursive font stack (`"Bradley Hand", "Segoe Print", cursive`) with a highlighter swipe behind it

**Option cards**
- A 2×2 grid; a single column under 640px.
- Each card shows its letter in a badge and its text.
- On hover, the card tilts toward the cursor in 3D (8° at most) and lifts with a soft shadow.
- **Hold to choose:** press and hold a card (pointer, Space or Enter, or keys 1–4 / A–D) for 450ms while a ring fills around its badge, using `ui.holdHint`. Letting go early cancels.
- Under reduced motion, or for any keyboard user who taps instead of holding, a second press within 2 seconds also confirms. Choices must never be hard to make.

### Phase 5: The consequence reveal

- The chosen card flies to the center and the other three fade out.
- The card flips in 3D to show two panels: "What you gained:" (lit in `accent`) and "What it cost:" (in a darker tone). Any `extra[characterId]` line appears under the cost in the margin-note style.
- The portrait crossfades to `moods[sid][optionId]`.
- The meters animate:
  - Each bipolar meter slides with a spring ease.
  - A chip such as "+2 Make it yours" floats from the card to its meter.
  - A meter that just moved pulses once.
  - Meters stay hidden while the player is choosing, as in v1.
- A particle burst plays from the card in the theme's style, on one `<canvas>` overlay with at most 180 particles:
  - `ink`: indigo and vermilion droplets with gravity and a splat
  - `turf`: green and gold flecks thrown in an arc
  - `sparks`: orange streaks that fade
  - `paper`: tumbling paper scraps and highlighter strokes
  - `dust` (title screen only): slow motes
- **Sound** is optional and off by default, with a toggle in the corner using `ui.soundOn` and `ui.soundOff`. It's synthesized with the Web Audio API, with no files:
  - a soft tick when hovering over a card
  - a low thump when a choice is confirmed
  - a paper swish on the flip
  - a short two-note chime when the profile reveals
  - The setting is kept in memory only.

### Phase 6: The profile reveal

- Crossfade to a deep version of the character's theme, and bring the profile card in with a 3D spin of about 700ms. Under reduced motion it simply appears.
- Show the profile `name` (typed out), the `concept`, and the `text`. Keep v1's placeholder styling for anything that starts with `[TEAM WRITES`.
- **Radar triangle.** An SVG triangle with one point per axis, each scaled −10 to +10. Draw the player's shape in with a stroke animation, and label each point with its leaning pole name.
- **Your week.** Under `ui.yourWeekHeading`, show the 5 scenarios as nodes on a line, each with the chosen letter. Hovering or focusing a node shows that choice's gained and cost text.
- **All 7 profiles.** Under `ui.allProfilesHeading`, show a grid of 7 small cards. The player's card shows the `ui.youBadge` badge and starts face-up. The others start face-down and flip to show `name` and `concept` when clicked. This gives the class something to talk about during presentations.
- "Play again" and "Play as someone else" both reset everything.

### Phase 7: Polish and tests

- **Reduced motion:** no 3D, no parallax, no particles, no typewriter, and only short fades.
- **Performance:**
  - A steady 60fps on a typical school laptop.
  - Animate only `transform` and `opacity`.
  - Run all animation from one `requestAnimationFrame` loop that pauses while the tab is hidden.
  - The finished file stays under 450 KB.
- **Accessibility:**
  - visible focus states everywhere
  - an ARIA live region that announces each consequence as text
  - every interaction can be done with the keyboard
  - contrast of 4.5:1 or better for all text in every theme
- **Tests.** Run the logic checks with scripts in `/tmp` only.
  1. The embedded JSON deep-equals `game-content.json`.
  2. Every pre-existing string is byte-identical to the backup's content. Diff the v1 and v2 content objects and report any change outside the added keys. The expected result is none.
  3. The profile simulation still matches v1: all 7 profiles reachable for every character, with the same counts as before.
  4. Play once as each character in a headless browser if one is available, and confirm zero console errors and zero network requests.
  5. Timing: reading at about 230 words per minute, with every animation left to play out, a full run comes in under 7 minutes. Report the estimate.
- **`BUILD_LOG.md` v2 entry:**
  - what was built in each phase
  - decisions made where this spec was silent
  - problems hit and how they were fixed
  - the test results
  - content notes for the team
  - a short "What the team should review" list (portraits, any text that now feels wrong in context)

## Done when every box is true

- [ ] It's one offline `index.html` under 450 KB, with zero network requests and zero console errors.
- [ ] `backup/index-v1.html` exists and is unchanged.
- [ ] All pre-existing content strings are unchanged. The new fields are merged, and the embedded JSON deep-equals `game-content.json`.
- [ ] There are four original portraits with five expressions each, blinking and reacting to choices.
- [ ] The 3D carousel works with drag, keys and buttons, and falls back to a swipe deck under 640px.
- [ ] Each character's theme, backdrop, particles and twist style render and look clearly different.
- [ ] Hold-to-choose works with pointer and keyboard, with the double-press fallback.
- [ ] The consequence reveal flips the card, changes the portrait's mood, animates the meters and floats the chips.
- [ ] The profile screen has the radar triangle, "Your week" and the flip grid of all 7 profiles.
- [ ] Sound is off by default and the toggle works.
- [ ] Reduced motion gives a calm, complete version of the game.
- [ ] The profile simulation is unchanged from v1.
- [ ] The estimated full run is under 7 minutes.
- [ ] `BUILD_LOG.md` has the v2 entry.
