# WorkDashboard: visual instructions

Rebuild the WorkDashboard shell and styling following these rules. Do not change any data or the format of anything saved: screen only.

**This file wins over the brief where they differ.** Add one line to `docs/DECISIONS.md` pointing here. It replaces, in the brief:
- the dock at the bottom (sections 1, 13.2, 13.8 and the keys in Settings): the menu moves to the top, icons only (section 3 below);
- the clock as its own panel in the top band (13.3 and the component table): it moves into the menu (section 3 below);
- the colored line and glow on the stage's edge (13.5): no colored border around any region;
- the reading font for the journal's Read view and the ceremony sheets (section 14): Segoe UI for all text, a serif only for the few titles named in section 6;
- the journal's Read view (7.x) and the ceremony sheets ("The sheet"): sections 9 and 10 below;
- the sizes in 13.2: use the grid in section 2 below.

Everything else in the brief stays: the moments, the adaptive rules, the data rules.

## 1. No card inside a card

Today there are four layers of frames: the window, a container with a teal border, the cards (clock, bar, Opening) and a panel inside Opening. It must become:

- **A single stage**, no border: background `#1d1f23`, radius 24px, 10px padding, shadow `0 14px 40px rgba(0,0,0,.35)`. The page behind it is `#15171a`.
- **Inside the stage, only islands side by side**, with a 10px gap between them. An island never sits inside another island.
- **Island content gets no frame of its own.** An open ritual (Opening) takes the content area directly, with no inner card. Separate parts with a label and a hairline, never with a box.
- **Island:** background `color-mix(in srgb, #2b2e34 94%, transparent)`, border `1px solid #ffffff16`, radius 22px, padding 8px 10px, shadow `0 16px 30px -14px #000, inset 0 1px 0 #ffffff12`.
- **No colored or glowing border around regions.** Remove the teal outline.
- **No empty space inside an island.** The island grows with its content, or the area scrolls.

## 2. Screen grid

```
┌──────────────── menu (292px + middle) ───────────┬──── day bar ─────────┐  95px
├──── tasks 292px ──────┬──────────────── content ──────────────────────────┤  rest
```

- Top row, 95px: the menu spans the tasks column and the middle one, and the day bar takes the rest.
- Bottom row: the tasks island (292px) and the page content.
- **Tasks and Future in one island:** Future is a section inside the tasks island, separated by a label, not a second island.
- Clicking the already-open page again hides the tasks, and the content takes the full width.

## 3. The menu (exactly like the reference)

The menu is a glass bar **at the top**, not at the bottom, and shows **icons only**, no text on the buttons.

- **Order, left to right:** the Now clock, the page icons, a flexible spacer, search, and ⋯ (more pages and Settings).
- **Bar:** background `#2b2e34e6`, radius 16px, padding `0 8px`, items centered with a 2px gap.
- **Page button:** 44×44px, radius 14px, 24px stroke icon (Lucide), no background, color `#939aa4`. On hover or when open, the color becomes `#c5c9cf` with background `color-mix(in srgb, #c5c9cf 7%, transparent)`.
- **Active page:** a marker that slides to the button, background `color-mix(in srgb, #a7b4c4 16%, transparent)`, outline `inset 0 0 0 1px color-mix(in srgb, #a7b4c4 28%, transparent)`, radius 11px. The transition is 0.34s `cubic-bezier(.3,.85,.25,1)`.
- **Search and ⋯:** narrow 30px buttons, icon 18px (search) and 22px (⋯), no background on hover; only the color brightens.
- **Hover tooltip:** page name and shortcut, below the button, in a bubble with background `#2b2e34`, border `#363a41`, radius 6px, 11.5px text.
- **Shortcuts:** Alt+1…n for pages, Alt+0 for Brain Dump, Ctrl+K for search.
- **Brain Dump counter:** a 14px dot at the icon corner, accent color `#a7b4c4`.

### The Now clock (inside the menu, on the left)

The big clock leaves its separate card and becomes the first button of the menu:

- A box with a 1.5px border, radius 14px, padding `5px 14px 5px 12px`.
- **Top:** the date at 10px, uppercase, letter-spacing .06em, color `#939aa4`. To its right, the elapsed time of the current activity at 10px, weight 500.
- **Middle:** the time at 36px, weight 500, line-height 1, letter-spacing -.02em.
- **Bottom:** the activity name at 11px, centered, truncated with an ellipsis.
- **With an activity running:** the border and glow use the activity color (`box-shadow: 0 0 10px <color 45%>, inset 0 0 12px <color 14%>`).
- **Paused or no activity:** gray border `#6a717b` at 70%, no glow.

## 4. The day bar

- It sits in the top row, right of the menu, **with no card around it**: no background, no border, no shadow.
- It shows the working hours and the now needle on a thin line, as it does today, just without the frame.

## 5. Color

- **Neutrals:** page `#15171a`, stage `#1d1f23`, surface `#24272c`, island `#2b2e34`, card `#2e3238`, border `#363a41`.
- **Text:** main `#c5c9cf`, strong `#e6e9ee`, soft `#939aa4`, muted `#6a717b`, time `#8fa6bf`.
- **Accent** (silver): `#a7b4c4`. Now: `#8fb4dd`. Done: `#79b394`.
- **Hairline separator:** `linear-gradient(90deg, transparent, color-mix(in srgb, #c5c9cf 18%, transparent), transparent)`.
- **Forbidden:** lilac or blue background gradients, pure white on dark, alert colors (yellow or amber).

## 6. Font

- **Segoe UI for all text:** `font-family: 'Segoe UI', system-ui, -apple-system, sans-serif`. Answers, journal lines, the mission, tasks, labels: all Segoe UI.
- **A serif only for these titles,** never for text I write:
  - the date title of the journal: `"Iowan Old Style", "Palatino Linotype", Georgia, serif`, 21px, weight 400, color `#e9ecf0`;
  - the ceremony's big title and its section titles: `Georgia, 'Times New Roman', serif`, weight 400 (sizes in section 10).
- **Weights:** only 400 and 500. No 600, no bold.
- **Sizes:**
  - label: 10px
  - meta and tooltip: 11.5px
  - small: 12.5px
  - body: 13px
  - reading (journal text and answers): 14px
  - island title: 15px
  - title: 17px
  - highlight: 19px
- **Section label** (TASKS, FUTURE): 10px, uppercase, letter-spacing .14em, color `#6a717b`, with the hairline below it. The margin is 6px, not a band.
- **Line-height:** 1.5 for running text, 1.35 for list rows, 1.2 for labels.
- **Numbers** use `font-variant-numeric: tabular-nums`.
- Set `-webkit-font-smoothing: antialiased` and `color-scheme: dark` at the root.

## 7. The ceremonies in the frame

The opening and the closing are ceremonies, not a form inside the island: see section 10.

## 8. How to check

- Open the screen and confirm no frame is left inside another frame.
- The menu is at the top, icons only, with the clock on the left.
- Tasks and Future are in one island.
- All text is Segoe UI; a serif appears only in the journal's date title and the ceremony titles.
- The journal is two islands that scroll together, reads the text by section 9b, matches section 9, and the opening and closing behave as section 10.
- The background is neutral gray, with no lilac gradient.
- Nothing behind the window shows through, and there are no blotches or bands of color anywhere (section 11).

## 9. The journal (Daily Log)

**Think of a markdown editor with a live preview.** The journal is **two islands side by side, the same size and the same font size:**

- **Left island: the raw text of the day,** editable, plain text with light syntax color (section 9b). Segoe UI 14px, line-height 22px.
- **Right island: the day drawn from that text** (the Daily Log below), also 14px with line-height 22px, so a line on the left and its drawing on the right have the same height wherever possible.
- **They scroll together.** Scrolling either one scrolls the other so that the same object is at the top of both. Sync by object, not by percentage: every drawn object carries the line range it comes from (`data-start`, `data-end`); on scroll, find the first visible line on one side and align the matching object on the other, interpolating inside an object. No feedback loop: the side being scrolled by the user leads, the other follows without echoing back.
- **Typing on the left redraws the right** after a short pause (about 150 ms), keeping the scroll aligned and never moving the caret.
- **A click on a drawn object** puts the caret at its first line on the left and scrolls it into view.
- Both islands use the island style from section 1; the gap between them is 10px. No island inside either.

The visual rules below describe the right island.

### Header

- **Left:** a tiny eyebrow `DAILY LOG` (10px, uppercase, letter-spacing .14em, `#6a717b`) and under it the date in full, "Thursday, December 17", in the serif title from section 6.
- **Right, in this order, icon buttons 28×28 with no background** (`#939aa4`; hover `#c5c9cf` on `#ffffff0f`): A− and A+ (text size), search, a small color dot (palette), `‹ Today ›` (Today dimmed when you are on today), calendar, a `Day | Month` segmented control, then the opening (sun), the closing (moon) and the raw text toggle (half circle).
- A hairline under the header: `linear-gradient(90deg, transparent, #ffffff30, transparent)`, inset 14px on each side.

### Sections

- The day is drawn from the text, in **two columns:** on the left, what is written during the day (mission and log); on the right, the ceremonies and every other section.
- **Section title:** a 1px hairline **above** it, `linear-gradient(90deg, <section color>, transparent 70%)` at 60% opacity; then a 14px line icon in the section color and the name: .75em, uppercase, letter-spacing .1em, weight 400, color `#939aa4`, 7px above and 12px below. Each section ends with one line of space (22px).
- **Section colors:** mission `#79b394`, log `#9aa4b3`, opening `#d9b36a`, closing `#7e98e0`, any other section `#8b95a5`. A list section can use a 14px line icon in its own color as the bullet (padding-left 22px, rows 3px apart).
- **Mission:** plain text, 1.06em, line-height 1.45, color `#e9ecf0`, Segoe UI. No box.
- **Tasks are not drawn in the journal:** they live in the tasks island.

### Log entries

- Line-height 22px; text 14px Segoe UI.
- **One entry per row:** flex, gap 10px, padding `calc(9px + 22px/4) 0`. Between entries, a **dashed** hairline `1px dashed #ffffff14`. No background, no radius, no shadow.
- **Marker:** a 26px column, the marker's line icon at 16px, stroke 1.75, round caps, in the marker's color. Open entries are a hollow circle; small notes, a small dot.
- **Title:** `#d3d7dd`, weight 400.
- **Details** (indented lines under an entry): 2px below the title, .89em, line-height 1.45, color `#939aa4`. A highlighted detail is `#e9ecf0`.
- **#names:** lilac `#c9a7d6`, no chip background.
- **Important entry:** a 2px bar on the left (`box-shadow: inset 2px 0 0 <important color>`) and 10px padding-left. Same text color.
- **Attachments:** thumbnails side by side, at most 160px wide, no caption.
- **A line the parser could not read** shows as written, only with a wavy underline. Nothing is hidden.

### Ceremony answers inside the journal

- A block with a 1px `#ffffff12` border, radius 18px, background `#ffffff05`, padding `13px 14px 4px`.
- The title takes the ceremony color (opening `#d9b36a`, closing `#7e98e0`).
- Each question-and-answer is a step on a thin timeline: a 7px dot in the ceremony color (hollow when unanswered), a 1px line down to the next dot at 35%, 20px padding-left. The question is .82em `#6a717b`; the answer `#d3d7dd`.

## 9b. How a day's text is read (the parsing rules)

These rules decide what an object is. Apply them exactly; at any doubt, ask me.

**Two kinds of markers open an object:**

- `## Section` : a line whose first characters are `##`. The rest of the line is the section's name.
- `@Marker` : a line whose first character is `@`. The word right after `@` is the marker; the rest of the line is the object's title.

**Where an object starts and ends:**

- A marker starts **only** when the line's first character is `@` or the line starts with `##`. An `@` or `##` anywhere else in a line is plain text.
- **Everything below a marker belongs to it.**
- An object ends **only** at the start of the next marker (`@` or `##`) or at the end of the day's text. Blank lines do not end an object; they are kept as space inside it.

**Inside an object, three kinds of lines:**

| Line starts with | It is | Drawn as |
|---|---|---|
| `-* ` | a **highlight** | a detail line in `#e9ecf0` |
| `- ` | a **detail** | a detail line, .89em, `#939aa4` |
| anything else | **free text** | a paragraph in `#d3d7dd`, as written |

- Highlights and details are indented under the object's title (section 9, "Log entries"); free text keeps its line breaks.
- Inside a `## Section`, the same three kinds apply: highlights and details become list rows, free text becomes paragraphs.
- **Lines before the first marker** of the day (**Proposed**, ask me): free text of the day, drawn as paragraphs at the top.
- Nothing is ever hidden or dropped: a line the rules cannot place is shown as written, with the wavy underline.

**Syntax color in the left island** (raw text, same font and size): the `##` line in its section color, the `@word` in its marker color, `-* ` and `- ` prefixes in `#6a717b`, #names in `#c9a7d6`. Only the color changes; the text and its width never do.

**Tests:** a fixture day with fictitious text covering every case (marker at the very end, blank lines inside an object, `@` and `##` mid-line, lines before the first marker, an empty object) with the expected objects and line ranges.

## 10. Opening and closing are ceremonies

The opening and the closing work like the ceremonies in my personal app. The steps and questions come from Settings and from me: never invent a question or a sentence. What follows is the form.

### How it opens

- From the sun (opening) or the moon (closing) in the journal header, or when the moment calls for it.
- It opens **beside the journal,** not in a dialog: the ceremony on the left (58%), the journal of the day on the right (42%), so I see my answers land in the text.
- **Idempotent:** opening it again on the same day only adds. What was already answered comes back filled in. Whether it happened is read from its section in the journal text, nowhere else.

### The hero (top of the ceremony)

- A tall header, 340px, painted with **the sky at the current hour:** dark, desaturated gradients that move through night, dawn, day, dusk and night again. The hour drives it, not progress.
- A soft glow where the sun or moon would be, and a canvas of particles: rising light dust in the morning; stars and, now and then, a shooting star at night. Off with reduced motion.
- **The eyebrow:** date · time · phase of the day (11px, uppercase, letter-spacing .11em, white mixed into the sky color at 66%).
- **The title:** the ceremony's name in the serif at 56px, weight 400, line-height 1, letter-spacing -.025em, with a small glowing dot after it. The words come in one by one (translate 20px, blur 7px to none, 1s, .16s apart).
- **Two short lines below it,** in the serif italic at 15px, each with a tiny uppercase label (10.5px, Segoe UI): something from the day before or from today, read from the journal. If there is nothing to show, the line is hidden, never filled with placeholder text.
- **The ribbon of the day:** a 5px horizontal band with the sky's colors from 05:00 to 24:00 and a glowing orb at the current time, at the bottom of the hero.
- When I scroll, the hero fades and slides, and a 34px sticky bar appears with a small orb, the ceremony's name and the ribbon at a smaller size.

### The sections (the steps)

- Below the hero, the steps are **one scrolling document,** not pages and not a wizard.
- **Each step:** a sticky header with a 24×24 tile (radius 7px, background `#2e3238`, border `#363a41`, a 14px line icon in the accent color) and the step name in the serif at 21px. Then its body, max 760px wide, 34px side padding.
- **Question:** 12.5px, `#939aa4`. **Answer field:** no box, only a 1px bottom line `#363a41` that becomes `#939aa4` on focus; text 14.5px Segoe UI; it grows with the text.
- **The path:** on the right edge, a thin vertical line with one dot per step (7px). Done steps are accent-colored, the current one is a 15px glowing orb, and hovering a dot shows the step name. A click scrolls to it.
- **On entering:** the hero comes in (1.4s), then the sections rise one after another (.9s, .09s apart), then the path and the sticky bar.

### How it ends

- **Hold the title to finish** (1.1s, with the hold drawn as it fills); a short click also finishes.
- **The ending:** a layer over the ceremony with a 46px circle and a check that draws itself, a 30px title and one line under it (14px, `#939aa4`). I give these sentences; until I do, use no text, only the check.
- Everything is saved into that day's journal text as its section, and nothing is lost if I close in the middle.

### Rules

- No boxes around questions, no checklists, no suggested answers in chips, no hidden or folded fields, no progress count.
- The sky, light and orb follow the real hour; never a fixed demo hour.

## 11. No see-through, no blotches

The brown and orange patches and bands behind the panels come from **what is behind the window showing through** (other windows, the taskbar, the wallpaper), blurred by the glass, plus color glows stacked on the stage. Fix it like this:

- **The window is opaque.** No Mica, no Acrylic, no `TransparencyKey`, no layered or transparent window. In WebView2 set `DefaultBackgroundColor` to opaque `#15171a` (alpha 255), and `html, body { background: #15171a; }`.
- **No `backdrop-filter` and no `filter: blur()` on any region.** The glass look comes only from the island color (`#2b2e34` at 94%) sitting on the opaque stage `#1d1f23`.
- **No decorative gradients on the stage, the islands or the views:** remove every `radial-gradient` and `linear-gradient` used as a background, glow or aura, and every colored inner shadow. The only gradients allowed are the 1px hairlines in sections 5 and 9, and the ceremony's sky (section 10), which lives only inside the ceremony's hero.
- **The moment color is not a background:** it may tint a label or a 1px line, never fill or glow behind content.
- **Check:** drag a bright window behind the app; nothing of it may show. Take a screenshot and look at the flat areas: one color each, no patches.

## 12. Forms (task card, settings)

The task card in the photo has boxed inputs inside a panel inside a frame. Same rules as everywhere:

- **It opens in the content area with no panel of its own:** the label (TASK) with its hairline, and "Back to the moment" at the right of the label.
- **Fields have no box:** only a 1px bottom line `#363a41` that becomes `#939aa4` on focus; text 14px `#c5c9cf`; field label 12.5px `#939aa4` above it.
- **Title** is the first line, 17px, no field box at all, editing in place.
- **Day, Starts, Ends** on one row, sized to their content (dates and times are short; do not stretch them across the width). Times use the app's own time picker, tabular figures.
- **Details** grow with the text; no fixed-height box and no resize handle.
- **Actions:** one row of small text buttons (13px, `#939aa4`, hover `#c5c9cf`), no pill borders. Delete stays small and apart, at the far right.
- **The status line** ("Open.") is 12.5px `#6a717b`, under the actions.
