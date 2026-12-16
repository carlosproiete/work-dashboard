# WorkDashboard: build brief, version 1

You will build **WorkDashboard** from an empty folder: a Windows desktop app for one person's working day. It holds a journal with opening and closing ceremonies, tasks as real entities, collections, a brain dump, search and a "work in weeks" chart, all inside one calm interface that adapts to the moment of the day.

`CLAUDE.md` in this folder holds the standing rules: read it first, and if it is missing, ask me for it before anything else. Then read this whole brief. Write no code until Phase 0 is done and I say go. Your first step is Phase 0, step 1.

## How to use this brief

- This brief is the spec. **At the slightest doubt, at any point, stop and ask:** when it is silent, ambiguous, or disagrees with my data or my machine. Do not ask about what it already decides.
- Items marked **Proposed** are defaults chosen without asking me. List them all in your Phase 0 plan, so I can confirm or change them in one reply.
- Save this brief unchanged as `docs/BRIEF.md`. Keep `docs/DECISIONS.md`, one line per answer I give you (date, question, decision). It records decisions, not my content: "Marker names: set in Settings", never the names, the questions or anything from my journal.
- When two goals collide, this order wins: 1) my data is never lost; 2) nothing leaves the machine; 3) calm and clarity; 4) everything else.

## 1. The product

- **One window for the working day.** On the left, always: today's tasks and future tasks. On top: a large clock and the day strip. In the center: one island that shows the one thing that matters now. At the bottom: Journal, Collections, Brain Dump and Work in Weeks, which open in place of the island.
- **The screen decides; I don't configure it day to day.** It reads the clock, my tasks and my ceremonies, and rearranges attention by fixed, visible rules. It never interrupts what I am doing.
- **Calm.** No scores, streaks, percentages or guilt. What happened is said in words.
- **Not in version 1:** cloud sync, accounts, other users, mobile or web versions, and integrations with other apps (mail, calendar, chat).

## 2. Working agreement

- Work in the phases of section 18. Each phase ends with: build, tests and type checks passing; a commit; a short report (what changed, how to run it, what you verified and how, what you did not verify, open questions); then my go.
- One question per message, with your recommendation and why. Group questions only when the answer is a single table, like the marker names.
- Talk to me in the language I write to you. Code, comments, commits, docs and the whole interface are in English.
- Ask before adding any dependency.
- Git is local: never add a remote and never push.
- Never work around a corporate control: proxy, package source, policy, antivirus, execution block. If something is blocked, stop and tell me. No admin rights, ever.
- Never put my data (journal, brain dump, attachments, marker names, ceremony questions) in a web search, a log, a test, a doc or a commit.

## 3. Phase 0: discovery (no code)

1. **Environment.** Report the .NET SDKs, Node, npm and git versions, whether the WebView2 Runtime is installed, the Windows version and the display scaling. Install nothing yet. If something is missing, or only an out-of-support version is there, ask.
2. **The journal file.** Ask me for its path. Read all of it, read-only: every day, nothing sampled or cut short. If it is large, go through it with a script that visits every entry, instead of printing it. Never write to it in this phase.
3. **Its anatomy.** Report, quoting my content only in tiny examples: the top-level shape; how days are keyed; the shape of a day; encoding, indentation and line endings; how lines, details, times, dates, importance, people, attachments and any ceremony answers appear; how many days and the date range; anything unusual (duplicates, empty days, unknown fields).
4. **Markers.** A table: each marker, how often it appears, its first and last date, one short example. In one message, ask me the full name of each and which ones are tasks, and propose an icon for each (a lucide icon name). I type only `@` and a few letters, so never guess a name.
5. **Conventions.** If my data does not make clear how details, time, date and importance are written, ask, proposing the conventions of 6.4.
6. **Ceremonies.** Ask me which questions I want in the opening and in the closing, in order. Never invent or rephrase one. If my file already holds ceremony answers, show me how they are stored and propose to keep that shape.
7. **Task lines already in my text.** If past days hold task lines, ask whether to turn them into tasks (**Proposed:** yes, after the backup, showing me the list first) or to leave that history as text.
8. **Workday and calendar.** Workday start and end, workdays, 12- or 24-hour clock (**Proposed:** 24-hour), and the date I joined the company.
9. **Folders.** Where the data folder lives (**Proposed:** `%USERPROFILE%\WorkDashboard\data`, outside the repository). Tell me if it sits inside a synced folder.
10. **The plan.** The phases, every Proposed item, and what the Phase 1 spike will check. Then wait for my go.

## 4. Architecture

```
CLAUDE.md
docs/BRIEF.md, docs/DECISIONS.md
host/          C#: window, WebView2, bridge, files, tray, notifications
host.tests/    xUnit
ui/            React + TypeScript + Vite
ui/src/design/ the design system of the Appendix, unchanged
sample-data/   fictitious data shaped like mine
scripts/       dev.ps1, test.ps1, build.ps1, publish.ps1
```

- **Host:** the newest supported .NET LTS SDK on the machine; WinForms (it has the tray icon and the clipboard built in) with the WebView2 control filling the window. No other runtime dependency without asking. Published self-contained, so it does not depend on the runtimes installed (**Proposed**).
- **UI:** React, TypeScript in strict mode, Vite and lucide-react; Vitest for tests. No UI kit, CSS framework, state library or date library: `Intl` and small helpers are enough.
- **WebView2:** its user data folder in `%LOCALAPPDATA%\WorkDashboard\WebView2`. The UI is served through a virtual host mapping (`https://app.workdashboard.example/`) and attachments through a second one (`https://files.workdashboard.example/`). Top-level navigation goes only to the app host. New windows are blocked; http and https links open in the default browser through the host. In release builds, dev tools, browser accelerator keys (so F5 cannot reload away typed text), autofill of any kind and external drop are off, and the default context menu appears only on editable text (cut, copy, paste, spelling). A strict Content-Security-Policy in the production `index.html`: the two hosts only, no inline scripts, nothing remote. The files host must accept requests from the app host, or images and the PDF frame will not load.
- **Bridge:** JSON over `chrome.webview.postMessage` and `PostWebMessageAsJson`. Requests `{id, method, params}`, responses `{id, ok, result | error}`, events `{event, data}`, typed on both sides from one documented list of methods. The host validates every request, and every path must resolve inside the data folder.
- **The host owns the disk; the UI owns the logic.** Parsing, tasks, moments, search and collections live in TypeScript. The host stores, backs up, copies attachments, reads the clipboard, keeps the timers for notifications and talks to Windows.
- **Development:** a fake bridge with fictitious data lets the UI run in a normal browser (`npm run dev`) for fast work and visual checks. The Vite dev server is for development only; the app itself opens no port.
- **Logs:** local and rotating, in `%LOCALAPPDATA%\WorkDashboard\logs`; events and errors only, never content.
- **Phase 1 spike.** Prove these before building on them, and report each one as works or fails: WebView2 starts; both hosts and the CSP; an image, a PDF (the built-in viewer in an iframe), a text file, audio and video load from the files host; Ctrl+V of a file copied in Explorer, and of a screenshot, reaches the host; a tray notification and its click; the Run entry without admin; the built exe runs under the company's policies.

## 5. Data and its safety

```
<data>/<my journal file>     keeps its name: the only source of truth for the journal and its tasks
<data>/braindump.json        the Brain Dump: timeless
<data>/settings.json         markers, ceremony questions, workday, join date, clock format, rules turned off
<data>/attachments/          pasted files, flat, unique names
<data>/backups/              the untouched original, daily copies, copies of new attachments
```

- **The journal is edited as a tree.** Load it as a JSON tree and change only what changed. The UI sends the whole day entries it changed (several in one request when a change spans days) with the version it read; the host swaps them in the tree and writes. Unknown fields and key order survive, and the writer matches the file's indentation, line endings and escaping (accented letters written as they are, unless the file escapes them), so a save changes only the bytes of what changed.
- **Round-trip gate.** Before the first write to my real file, load it and save it, unchanged, to a temporary file, and compare the bytes. If they differ, write nothing: show me the diff and ask. Keep a test that does the same with the sample data.
- **Backups.** The untouched original, once, as `<name>.before-workdashboard.json`, never overwritten. A daily copy of the journal, the Brain Dump and the settings, keeping the last 30 (**Proposed**). The daily backup also copies the attachments that are new since the last one (**Proposed**).
- **Atomic writes.** Write a temporary file in the same folder, flush it to disk, then replace the original. Never leave a half-written file.
- **Changes from outside.** Before every write, check that the file is still what the app last read. If not, write nothing and show "Changed outside WorkDashboard" with Reload and Keep mine (Keep mine first copies the outside version to the backups).
- **A file that cannot be read** opens read-only, with the error and the path on screen; nothing is written until it is fixed.
- **Saving shows.** Saving, Saved, or Not saved with Retry. Typed text stays on screen until it is saved; quitting with unsaved text asks first.
- **Identity.** Tasks and Brain Dump items have stable ids (**Proposed:** GUIDs). Days are identified by their date key, as my file does. Nothing is ever identified by position.
- **Formats.** Dates `YYYY-MM-DD`, times `HH:mm`, timestamps ISO 8601, unless my file already uses others; then follow it.
- **A day entry** holds its text, its tasks and its ceremony answers, in the shape my file uses. Ask before adding a field; never remove one.
- **Task metadata the app keeps by itself,** fields I never fill (**Proposed**): created, updated, and work sessions (the start and end of each time it was In progress).
- **The Brain Dump file** (**Proposed**): `{ "version": 1, "items": [ { "id", "text", "createdAt" } ] }`.

## 6. Writing syntax

### 6.1 Markers
- `@` followed by one or more letters, at the start of a line (after optional indentation), then a space, `!` or the end of the line. Confirm this against my data.
- Each marker has its letters, a full name, an icon, a color (14.2) and whether it is a task marker, all editable in Settings.
- An unknown marker is kept, shown with its letters in a neutral color, and Settings offers to name it.

### 6.2 People
- `#Name` inside a marker block (the marker line and its details) is a person: a letter, then letters, digits, `.`, `_` or `-`. Elsewhere, `#` is plain text.
- People are grouped without regard to case and shown with their most used spelling.

### 6.3 Details
Lines that belong to the marker line above them, indented or starting with `- `, as my data does.

### 6.4 Time, date and importance
Follow my data. If it has no convention (**Proposed**): `HH:mm` or `HH:mm-HH:mm` in a task line sets start and end; `YYYY-MM-DD` sets the day; `!` right after the marker marks it important (`@t! Send the report`).

### 6.5 Attachments
`[name]` or `[name:WxH]`, where `name` is an existing attachment (compared without regard to case) and W and H are CSS pixels. Anything else in brackets is text.

### 6.6 Links
`http://` and `https://` addresses become links that open in the default browser.

### 6.7 Help while typing
- In the raw text and in the Brain Dump, `@` at the start of a line opens the marker menu: letters, full name and icon, filtered as I type; Enter or Tab inserts it, Esc closes.
- `#` in a marker block suggests known people.

### 6.8 Parsing
Pure functions with tests. No guessing from words.

An example, fictitious, with placeholder markers:
```
@t Send the report to #Ana 14:00
  - numbers from the last sprint
@n The API draft looks fine [api-draft.pdf]
[whiteboard.png:320x180]
A plain line stays as written.
```

## 7. Tasks

- **Fields:** title, date, start and end (optional), status (Open, In progress, Done, Canceled), important, details, people (the `#names` in the title and details, kept as a list).
- **One task In progress at a time** (**Proposed**): starting another returns the current one to Open, with Undo.
- **From the text** (confirm in Phase 0): a task block, the task line with its details, becomes a task when I leave the raw text (Done, Esc, another day, another view or quitting), never while I type, and leaves the text. Time, date and importance written in the line fill the fields; the `#names` stay in the title. A toast names the task, with Undo.
- **Moving** changes only the date: Tomorrow, Next workday, Pick a date. The id stays. A move across days is written in one request.
- **Canceling** is offered before deleting; deleting asks nothing and offers Undo.

### 7.1 The two islands
On the left of every screen, never covered.
- **Tasks** (above): today's tasks and the open tasks of past days. Order: the task in progress; today's timed tasks by start; important tasks; today's other tasks; then the open tasks of past days, newest first (**Proposed**). A past day's task shows its date in muted text: no overdue color, no "late". Today's done and canceled tasks fold into a quiet "Done" line at the bottom.
- **Future** (below): tasks dated after today, grouped by day ("Tomorrow", "Fri, Dec 18"). Days beyond the next seven fold into "Later" (**Proposed**).
- **A row:** the design system's task row (14.2): the circle, the time if any (tabular), the title (two lines at most, all of it on hover), its people, and the date for a past day. Important and done use the row's own modifiers. In progress: tinted with the Focus color.
- **On a row:** a click opens the task card, where every field edits in place. The circle toggles Done. A context menu, and keys when the row has focus: S start or pause, Space done, M move, I important, Enter edit, Delete cancel (Shift+Delete deletes), always with Undo.
- **Adding:** an "Add a task" line closes each island. Enter creates the task for today (Tasks) or for the next workday, with a date picker (Future). It takes the same syntax as the journal (time, `!`, `#name`).
- Each island scrolls inside itself; the page never scrolls.

## 8. Journal

- **A page per day.** Its header: the date ("Wednesday, December 16"), previous and next (Alt+Left, Alt+Right), Today, a month calendar with a dot on the days that have content, Opening, Closing, Read or Edit, and the save state.
- **Read** (the default): the day set like a good reading page, in the reading font, at most 72 characters wide. In order: the day's tasks (compact rows, from the entities), the opening answers, the text, the closing answers. Each marker line shows its icon in its color; `#names` are person chips; times are tabular; details are indented and softer; plain lines are paragraphs; blank lines keep their space; attachments show in place (8.2); links open in the browser.
- **Edit:** the whole day as one plain text, in the design system's plain-text editor (14.2). No blocks and no per-line editing. Double-clicking a line in Read opens Edit with the caret on that line; Esc or Done returns. No focus ring or highlight: the caret is enough. Autosave about 800 ms after the last key and on leaving (**Proposed**).

### 8.1 Ceremonies
- **Opening and Closing,** each a list of my questions, kept in Settings, where I add, edit, remove and reorder them without code.
- **The sheet:** each question in a small, soft label, my answer under it in the reading font, in a plain writing area that grows with the text. No boxes, checklists, suggested answers, hidden or folded fields, or progress.
- **Idempotent:** I can open a ceremony any number of times on a day; it shows what is written and lets me complete or change it. A question added later appears empty. An answered question that I later remove from Settings still shows on the days it was answered.
- **Storage:** each answer is saved with the question as it was asked, in the day entry (in my file's shape, if it has one). Changing the questions never changes past days.
- **Written:** the opening counts as written when any of its answers has text. So does the closing, and a written closing closes the day. No extra flags.
- **Keys:** Tab and Shift+Tab move between answers; Ctrl+Enter or Esc closes the sheet (everything is already saved).

### 8.2 Files: the journal is a personal library
- **Ctrl+V of any file** copies it into `attachments/` and inserts `[name]`: at the caret in Edit, at the end of the day's text in Read. The host reads the Windows clipboard itself: a list of files (copied in Explorer), or an image (a screenshot, an image copied from a page). In the paste event, when `clipboardData.types` includes `Files`, prevent the default, ask the host to save what the clipboard holds, then insert the notations with `document.execCommand('insertText')`, which keeps the editor's Undo. Anything else pastes as text, as usual. In Read, a toast offers Undo.
- **Names:** the original name is kept. If it already exists, a counter goes before the extension (`report-1.pdf`, `report-2.pdf`, compared without regard to case). `[` and `]` in a name become `(` and `)`. An image without a name gets `image-YYYY-MM-DD-HHmmss.png`.
- **Images** show in Read as thumbnails (**Proposed:** 120 px tall); a click opens them full size, and Esc closes. A resize handle in the corner keeps the proportion and, on release, writes `[name:WxH]`; the page renders from the notation. Double-clicking the handle returns to `[name]`. With the image focused, + and - resize it.
- **Other files** show as a chip with a type icon and the name. Text, Markdown, code and CSV open as wrapped text in a dialog; PDF in the built-in viewer; audio and video with native controls. Word, Excel and PowerPoint files (`.docx`, `.doc`, `.xlsx`, `.xls`, `.pptx`, `.ppt`: an allowlist in the host) open in their Windows application with one click. Every file has Show in folder.
- **Never run anything.** The app never opens or runs executables or scripts: Show in folder only. HTML is shown as text, never as a page; SVG only as an image.
- **Large files** copy in the background, with the save state showing it.
- An item the clipboard cannot give as a file (a message dragged out of a mail client, for example) saves nothing and says: "Can't paste this item. Save it to a folder first."
- The app never renames, changes or deletes an attachment. Removing `[name]` from the text leaves the file where it is.

## 9. Brain Dump

- A timeless list to carry along. A capture line at the top ("Write anything"): Enter saves, Shift+Enter starts a new line. Each item shows its text and its creation date, muted. Newest first.
- Edit in place; Delete with Undo. No states (new, doing, done) and no suggested markers: an item is just text.
- **Anything with a marker goes straight to today's journal.** On saving, each marker block in the item (the marker line with its details) leaves it: task markers become tasks for today; any other marker is appended to the end of today's text. What has no marker stays as the item, and an item left empty is not kept. A toast says where each block went, with Undo.

## 10. Collections

- **The list:** one collection per non-task marker (full name and icon), then People, Tasks and Files (**Proposed**). The chosen one shows its items, newest first, grouped by month, with a filter field.
- **A marker's collection:** every line with that marker, with its details and its date. A click opens the day at that line, which is highlighted briefly.
- **People:** every `#name`, the most recently mentioned first. A person shows everything that mentions them, lines and tasks (with their status), newest first.
- **Tasks:** every task, filtered by status and by person.
- **Files:** every attachment, newest first, with its type icon and the day it was pasted; it opens as in the journal.
- Everything is read from the journal and the tasks. Nothing is copied.

## 11. Search

- **Ctrl+K anywhere in the app** opens a palette over the stage. It searches the journal text, the ceremony answers, the tasks, the Brain Dump and the attachment names.
- Words (all must match), "exact phrases", `@letters` for a marker, `#name` for a person. Case and accents are ignored. Results are grouped (Tasks, Journal, Brain Dump, Files), newest first, with the matches highlighted. Up, Down and Enter open one; Esc closes.
- In memory. If a search ever takes more than 100 ms, add an index.

## 12. Work in Weeks

- **The grid:** one square per week, one row per year of work. Row 1 starts in the week I joined; each next row starts on the anniversary week, so a row has 52 or 53 squares and the rows never drift. No end date: the current row runs to its end, and a new row appears when the next year of work begins.
- **Squares:** weeks with anything written (text, tasks or ceremonies) are filled; weeks without are quiet; the future weeks of the current row are outlined; the current week has a ring. No intensity scale, no counts, no "weeks left", no percentages.
- Rows are labeled "Year 1", "Year 2". Weeks start on Monday (**Proposed**). Hover shows the dates ("Dec 14 - Dec 20, 2026"). A click opens the week beside the grid: its days, the first line of each, and a way into the journal. The arrow keys move between squares; Enter opens one.
- Make it beautiful: squares of 9 px with 3 px gaps (**Proposed**), a quiet and exact grid.

## 13. The adaptive experience

This is what makes the product: spend your best design effort here. **The whole app adapts,** not only the center: the left islands, the journal, the Brain Dump and every view.

### 13.1 Principles
- **Context decides:** the clock, the workday in Settings, today's tasks, what is in progress, and whether the opening and the closing were written. Nothing to set day to day.
- **One focal point,** one primary action, at most three choices. The rest is periphery: smaller, dimmer, one hover away.
- **Change is slow and spatial:** things grow, dim and move in place. Nothing flashes, bounces, loops or pops over my work.
- **Every adaptation explains itself** in one line, and I can turn its rule off.
- **I never lose my place.** Adapting never takes focus, moves the caret, switches what I am looking at, closes what I opened or discards text. While I type, layout changes wait. No update re-creates a scrolling area, so scroll positions stay.
- **A live number appears once.** Elapsed time and countdowns show in one place only: with the island in view, the clock says when ("since 09:32", "at 14:00") and the island says how long ("42 min", "in 8 min"); with a view open, the clock says how long.
- **Panels hug their content:** no empty space inside a panel, no panel inside a panel.

### 13.2 Layout
At 1920x1080, in Focus (the left column, the top band and the dock are dimmed; the island is not):

```
+--------------------------+ +--------------------------------------------------------------------------+
| TASKS                    | | +------------------------------------+                                   |
| ( ) Draft release notes  | | | WED, DEC 16 | IN PROGRESS          |      []  |         [==]  [==]     |
| ( ) 14:00 Sync with #Ana | | | 10:42       | Draft release notes  |    ### ##|                        |
| ( ) 16:00 Sprint demo    | | |             | since 09:58          |  08    10    12    14    16    18 |
| ( ) Send the report      | | +------------------------------------+                                   |
| ( ) Update the docs      | |                                                                          |
|     Dec 12               | |       +----------------------------------------------------------+       |
| Done                     | |       | Focus                                                    |       |
| Add a task               | |       | Draft release notes                                      |       |
+--------------------------+ |       | 44 min                                                   |       |
+--------------------------+ |       | Collect the merged items, ask #Ana about the API         |       |
| FUTURE                   | |       | Next: 14:00 Sync with #Ana                               |       |
| Tomorrow                 | |       | [ Done ]  [ Pause ]                                      |       |
| ( ) 10:00 1:1 with #Ben  | |       | -------------------------------------------------------- |       |
| Fri, Dec 18              | |       | A task is in progress.                         Why this? |       |
| ( ) Plan the sprint      | |       +----------------------------------------------------------+       |
| Later                    | |                                                                          |
| Add a task               | | Journal   Collections   Brain Dump   Work in Weeks     Search   Settings |
+--------------------------+ +--------------------------------------------------------------------------+
```

- The app is the left column and the stage. The stage has the top band (the clock and the day strip), the center (the Moment Island) and the dock (Journal, Collections, Brain Dump and Work in Weeks; Search and Settings at the far right).
- Sizes (**Proposed**): the left column `clamp(210px, 18vw, 250px)`; the top band 100 px; the dock 38 px; gaps 12 px; the clock's slot `clamp(310px, 40%, 470px)`.
- Fluid from 1280x720 to 2560x1440, with `clamp()` and container queries. When the viewport is under 600 px tall, the top band and the large type shrink: the band to 78 px, the clock to 42 px, the title to 24 px, the big number to 48 px, the Rest time to 66 px. Respect Windows scaling and the zoom: lay out fluidly, and never fit the page by scaling it with CSS `zoom` or `transform`. Below 1280x720 the page may scroll; do not design for it.

### 13.3 The clock
A panel at the left of the top band, in a fixed slot, so the strip never moves when the clock grows.
- The time, large (60 px, tabular), with the date small above it. When nothing is going on, only that.
- **It transforms.** In Focus it grows sideways, past a hairline: a small "In progress" label, the task title (22 px) and "since 09:32". When a timed task is 10 minutes away or less (this wins over Focus): a "Coming up" label, the title and "at 14:00". With a view open, the last line says how long instead ("42 min", "in 8 min"). From 30 minutes before a timed task, only its border takes the Coming up color.
- In Focus, a click on the clock offers Pause and Done.
- In Rest it fades away; the island shows the time.

### 13.4 The day strip
To the right of the clock, across the top band.
- It spans the workday with an hour on each side (**Proposed**) and stretches to include any timed task outside it. Hour labels every two hours, tabular and muted.
- Upper row: timed tasks as outlined blocks, the important ones with an edge in the important color. Lower row: the work sessions as filled blocks in the Focus color. A thin "now" needle across both rows, with a faint glow in the moment color, moving every minute.
- No labels, totals or percentages. Hover shows the title and the times; a click opens the task.
- It dims in Focus and fades away in Rest.

### 13.5 The Moment Island
- One panel, centered in the stage, that **grows and shrinks in place**: S 420 px (Rest), M 650 px (Focus, Coming up), L 770 px (Start, Pause, Closing), XL 920 px (a view is open), never wider than the stage. Its height is its content, at least 210 px.
- **Anatomy:** a label (the moment's icon and name, in the moment color), the body, the actions and the "why" line. Only the body scrolls, when a long list needs it.
- **Type:** title 30 px; the big number 62 px, tabular, with an 18 px suffix; the Rest time 90 px; support 15 px; meta `--ld-tam-meta`; actions 32 px tall.
- **Color** (14.2): the stage's edge carries the moment color, as a fine inner line (1.5 px at 38%) and a soft inner glow; at a timed task's "now", the line is 3 px at 70% and the glow stronger. The island's aura and its label take the same color. It is a registered CSS custom property (`@property`, syntax `<color>`), so it changes over 1.2 s.
- New content enters with a short fade and a 6 px rise.
- **Why this?** The rule in one muted line, and a "Why this?" button that opens, in place, the facts the rule looked at (two or three lines) and "Turn off this rule" (not for Pause or Rest). A rule turned off stays off; Settings > Rules turns it back on.

### 13.6 Moments
A pure function of (now, data, settings, rules turned off), with tests at every boundary; it never reads the clock itself. Evaluate it every 30 seconds and on every change. The first match wins.

| # | Moment | When | The island shows | Actions |
|---|---|---|---|---|
| 1 | Coming up | an open timed task starts within 10 minutes, until 5 minutes after its start, unless dismissed | the title; big "in 8 min", "now" from 2 minutes; details and people | **I'm on my way** (starts the task); Not now (dismisses it for today) |
| 2 | Focus | a task is In progress | the title in the moment color; the elapsed time, big; details and people; at the bottom, "Next: 14:00 Sync with #Ana" | **Done**; Pause |
| 3 | Rest | the day is closed, or it is not a workday, or the workday is more than an hour away | the time, very large, centered; one muted line: "The day is closed.", "No workday today." or "The workday starts at 09:00." | none |
| 4 | Closing | the workday has ended | "What happened today": today's done tasks by title, only what happened (no line for nothing); "This morning:" and the first answer of today's opening, unchanged; "Still open": today's open tasks, each with "Move to next workday" (moves it at once, with Undo) | **Close the day** (opens the closing sheet) |
| 5 | Start | from an hour before the workday, while the opening is empty and no task has started today | "Open the day", and under it the first timed or important task ("First: 09:30 Stand-up") | **Open the day** (opens the opening sheet); start the first task |
| 6 | Pause | otherwise | "What's next?" and up to three choices: the next timed task, then important open tasks, then the task I paused last. Each choice has a small label ("At 14:00", "Important", "Resume"), the title and one line. With none: "Nothing planned." and the add line | each choice starts its task |

The "why" lines:
- Coming up: "A timed task starts in 10 minutes or less." Facts: the title and its time; "At 30 minutes only its color changes, at 10 it shows here, at 2 it says now."
- Focus: "A task is in progress." Facts: when it started; "The rest of the screen dims until you pause or finish it."
- Closing: "The workday ended at 18:00." Facts: "This stays until the closing has an answer."
- Start: "The workday is starting and today's opening is empty." Facts: "This stays until the opening has an answer or a task starts."
- Pause: "Nothing is in progress." Facts: "Choices: the next timed task, then important tasks, then what you paused last."
- In Rest the island has no label and no "why" line.

### 13.7 Warnings in stages
For a timed task: at 30 minutes, color only (the clock's border, the task's time in its row, its block on the strip); at 10, the Coming up moment; at 2, "now"; at its start time, a Windows notification. The app plays no sound of its own.

### 13.8 Views open in place of the island
- Journal, Collections, Brain Dump, Work in Weeks, Settings and the ceremony sheets open in the center, as the island at XL. Their dock button stays lit; clicking it again, Esc, or "Back to the moment" returns.
- While a view is open, the clock carries the moment (13.3) and the stage edge keeps its color. When the moment changes, only they change; the view stays where it is.
- Views never close by themselves.

### 13.9 How each part adapts

| Moment | Left islands | Journal and sheets | Brain Dump | Window |
|---|---|---|---|---|
| Start | Tasks shows times larger and lights the first task | opens at today's opening while it is empty | as usual | as usual |
| Focus | dim to 30%, except the task in progress; hover or keyboard focus lights them | opens without ornaments: the date and the text | opens as one capture line over the island, which stays | the top band and the dock dim to 30%; hover or focus lights them |
| Coming up | the task's time in the Coming up color | the clock counts down | as usual | as usual |
| Pause | as usual | as usual | as usual | as usual |
| Closing | today's open tasks show "Move to next workday"; Future opens the next workday | opens at the closing while it is empty | as usual | as usual |
| Rest | Future shows the next workday first | as usual | as usual | dims; with a view open, full brightness |

### 13.10 Motion
The moment color 1.2 s; the island's size 0.5 s; content entering 0.4 s; dimming 0.8 s; hover and small changes with the design system's durations; easing `--ld-curva-deslize`; the needle moves once a minute over 1 s. With reduced motion, everything is instant.

### 13.11 Tone and words
- English, sentence case, short and plain. No exclamation marks, emoji, praise, blame, urgency or jokes.
- Say what happened, in words. Never compare planned and done; never "x of y", percentages or streaks.
- My words are mine: ceremony questions and anything personal come from me. The labels and lines in this brief are the app's voice. Ask before adding any other sentence (greetings, tips, encouragement, summaries).

## 14. Visual language and design system

### 14.1 The design system is given
- **Use it exactly as it is.** The Appendix holds the design system: its tokens and the CSS of its components. Copy each file unchanged into `ui/src/design/`, with the same names and folder, and import them in the order listed there. Never rename, translate, reformat, extend or "fix" these files, their classes or their tokens. Their names are not in English and stay that way: the one exception to "code in English". WorkDashboard's own CSS lives in other files and builds on them.
- **The root.** The components work only inside an element with the class `ld`, which sets the font, the text color and the box model. Put it on the app's root element. Use the default palette (no `data-paleta` attribute).
- **Scale.** Its sizes are CSS px drawn to be seen at 135%. The host's default zoom makes one CSS px 1.35 screen pixels: 135% at 100% Windows scaling, 108% at 125%, 90% at 150% (**Proposed**). Every size in this brief is in those CSS px; window and screen sizes (1280x720, 1920x1080) are screen pixels.
- **Your own CSS** takes every color, radius, shadow, duration, curve and layer from the tokens (`var(--ld-...)`), and the type tokens for ordinary text. Only the stage's large type (13.3, 13.5) and one-off geometry are written in px.
- **Type:** `--ld-fonte` for the interface; `--ld-fonte-leitura` for the journal's Read view and the ceremony sheets; the plain-text editor keeps its own. Tabular figures (`.ld-num`) for every time. Two weights: `--ld-peso-normal` and `--ld-peso-medio`. Never pure white text.
- **Icons:** lucide-react line icons with `.ld-icone`, stroke 1.6, 16 px. Never emoji.
- **Text color:** what must be read to act uses `--ld-texto-forte`, `--ld-texto` or `--ld-texto-suave`; `--ld-texto-apagado` only for labels, dates and hints.
- **The gallery** (Settings > Design system) shows every token, every component in every state it has (default, hover, focus, active, disabled, empty, loading, error) and every moment, with fictitious data.

### 14.2 What comes from where

| WorkDashboard | Design system |
|---|---|
| The page and the stage | the page on `--ld-fundo`; the stage on `--ld-palco`, with `--ld-raio-palco` and `--ld-sombra-palco` |
| Tasks, Future, the clock and the Moment Island | `.ld-ilha`, the glass island; the clock's is also `.ld-ilha--justa` |
| The island's moment color | `.ld-ilha--aura`, with `--ld-ilha-aura` set to the moment color; the label's text takes it too |
| Views in the island's place | the island at XL: `.ld-ilha--leitura` for the journal, `.ld-ilha--solida` for the Brain Dump (**Proposed**) |
| Section titles (Tasks, Future, the island's label) | `.ld-rotulo`, `.ld-rotulo-texto`, `.ld-rotulo-acao` |
| Buttons | `.ld-botao` with `--m` or `--p`: `--contorno` for the island's actions, `--pilula` for the dock (`--ativo` while its view is open), `--icone` for icon buttons; `.ld-botao-atalho` shows a key while Alt is held |
| Task rows | `.ld-tarefa`: `.ld-tarefa-bolinha` (the circle that marks Done), `.ld-tarefa-hora`, `.ld-tarefa-titulo` (people and a past day's date in its `small`), `--importante`, `--feita`; never `--atrasada` |
| The clock | `.ld-relogio`: `.ld-relogio-data` above, `.ld-relogio-hora` below |
| Tooltips | `.ld-dica` |
| Menus, popovers and the context menu | `.ld-flutuante`, `.ld-flutuante-titulo`, `.ld-flutuante-grupo`, `.ld-flutuante-item` |
| Details on hover (the day strip, the week grid) | `.ld-balao-*` inside a `.ld-flutuante` |
| Scrolling areas | `.ld-rola`; `.ld-rola--esmaecer` fades the edges |
| Toasts | `.ld-aviso.ld-aviso--pilula` |
| The journal's Edit view | `.ld-etc`: a transparent textarea (`.ld-etc-campo`) over a copy of the same text drawn underneath (`.ld-etc-fundo`), with the same font, padding and wrapping, so the copy is what shows. Its chip and bell classes serve a feature this app does not have |
| Kept, unused in version 1 | `.ld-fio`, `.ld-anel`, `.ld-relogio-agora`, `.ld-checkpoint`, `.ld-menu` |

Colors with a meaning, all from the tokens:
- **Moments:** Start `--ld-base-grupo-ritual`, Focus `--ld-base-grupo-trabalho`, Coming up `--ld-base-azul-avisou`, Pause `--ld-base-grupo-saude`, Closing `--ld-base-lilas`, Rest `--ld-base-neutro-400`.
- **Markers:** the ten `--ld-base-grupo-*` colors, given out in the order they are declared (**Proposed**) and changeable in Settings; an unknown marker uses `--ld-texto-apagado`.
- **Meaning:** people `--ld-pessoa`, important `--ld-importante`, done `--ld-feito`, times `--ld-texto-hora`, focus `--ld-foco-anel`, selection and the caret from `--ld-acento`.
- **Work in Weeks** (**Proposed**): filled weeks `--ld-acento`, quiet weeks `--ld-realce`, future weeks outlined in `--ld-borda-fina`, the current week ringed in `--ld-texto-forte`.

### 14.3 Components to build
React components, each built once over these classes: Island, Label, Button, Icon, Tooltip, Floating (menus and popovers), ScrollArea, TaskRow, Clock, Toast, PlainTextEditor. WorkDashboard's own, from the tokens: AppFrame, Stage, DayStrip, MomentIsland, WhyLine, OptionCard, TaskCard, PersonChip, MarkerIcon, FileChip, Thumbnail, ImageViewer, Dialog, Palette, SaveState, Calendar, WeekGrid, EmptyState. Look for a component before you create one.

## 15. Settings

A view like the others (Ctrl+,), in sections:
- **Markers:** letters, full name, icon, color and whether each is a task marker; unknown markers waiting for a name.
- **Ceremonies:** the opening and closing questions, to add, edit, remove and reorder.
- **Workday:** start, end and workdays; the 12- or 24-hour clock.
- **Work in Weeks:** the date I joined.
- **Rules:** each moment, on or off (Pause and Rest are always on).
- **Windows:** start with Windows.
- **Data:** the data folder and the backups, with Open folder, and how to restore a backup.
- **Design system:** the gallery.

## 16. Windows

- **The window** remembers its size, position and maximized state; dark title bar; minimum 1280x720; title "WorkDashboard".
- **One instance:** a second launch brings the first one to the front.
- **Tray:** a simple, original line mark, drawn in code (no image tools or icon packs) and crisp from 16 to 32 px; the window uses it too. Menu: Open, Start with Windows, Quit. A double-click opens the window. Closing the window keeps the app in the tray; the first time, a notification says so.
- **Notifications:** at a timed task's start, a Windows notification with its title and time, through the tray icon's balloon (Windows shows it as a notification, and it needs no extra package); a click opens the app on that task. The UI sends the host the upcoming timed tasks (today and tomorrow) after every change, and the host keeps the timers, because the page may be throttled while hidden.
- **Start with Windows:** an entry under the current user's Run key, no admin; on by default (**Proposed**), with a switch in the tray and in Settings.
- **Quit** saves everything pending first; if something cannot be saved, it asks.
- **Zoom:** Ctrl+wheel, Ctrl+= and Ctrl+- move it in steps of 10%, from half to twice the default of 14.1; Ctrl+0 returns to the default; remembered. The host sets the WebView's zoom, since the browser's own keys are off.
- **Keys:** Ctrl+K search; Alt+1 to Alt+4 open the four views; Ctrl+, Settings; Esc back to the moment. Holding Alt shows the keys on the dock.

## 17. Quality bar

- **UI tests (Vitest):** the parser (markers, unknown markers, people, details, attachments and their sizes, links); task conversion; Brain Dump routing; the moment function at every boundary (a minute before and after each rule); the week grid (rows of 52 and 53, joining mid-week); search normalization.
- **Host tests (xUnit):** the journal store (a round trip is byte-identical; a day swap keeps every other byte; unknown fields survive; a failed write leaves the original intact; outside changes are detected; the first backup is never overwritten); attachment names (counter, case, brackets); settings defaults.
- **Types:** strict; `any` only at the bridge boundary, where every message is validated.
- **Speed:** first paint under 1.5 s; typing never lags in a 5 MB journal; search under 100 ms.
- **Accessibility:** everything by keyboard, in a sensible order; visible focus everywhere except the writing areas; text that must be read to act at least 4.5:1 (14.1); names for icon buttons; moment changes announced politely to screen readers; targets at least 24 px; reduced motion.
- **Looking:** every screen at 1280x720, 1920x1080, 2560x1080 and 150% scaling, with empty days, 200-character titles, 50 tasks, a 5,000-line day and a failed save. Nothing overflows, is cut off or jumps. If you can take screenshots, do; otherwise ask me to look.

## 18. Phases

| Phase | Delivers | Gate |
|---|---|---|
| 0 | Discovery and the plan (section 3) | my go |
| 1 | Repository and scripts; host, WebView2, bridge and the spike report; the design system copied in, its components and the gallery; the frame with fictitious data | I approve the look and the spike |
| 2 | The journal store, Brain Dump and settings files, backups, the round-trip gate, attachment plumbing; sample data shaped like mine | tests green, my go |
| 3 | Tasks and both islands; the clock, the day strip, the Moment Island, the moments, "why" and rules; notifications through the tray icon | usable for a day with sample data, my go |
| 4 | The journal: Read and Edit, markers, people, task conversion, ceremonies | my go |
| 5 | Files in the journal | my go |
| 6 | Brain Dump, Collections, Search | my go |
| 7 | Work in Weeks; 13.9 checked across every view; Settings complete | my go |
| 8 | The tray menu and closing to the tray, start with Windows, publishing to a user folder (the previous version kept for rollback), README; the first run with my real data, only when I say, through the round-trip gate | my go |

## 19. Done for version 1

- [ ] The Phase 0 decisions are recorded, and my real file passed the round-trip gate (or I approved the diff).
- [ ] Everything in sections 5 to 16 works with my real data, with nothing lost in a full working day.
- [ ] Every moment is right at its boundaries (tests) and visible in the gallery.
- [ ] No page scroll from 1280x720 to 2560x1440; nothing is cut off; long text behaves.
- [ ] The main flows work by keyboard alone.
- [ ] Nothing leaves the machine: no network request from the app, no port open.
- [ ] Publishing needs no admin, and the previous version stays for rollback.
- [ ] The README says how to run, build and publish, where the data and the backups live, and how to restore a backup.

## Appendix: the design system files

In import order. Their comments were left out; the code is complete and unchanged.

### `tokens.css`

```css
:root, :host {
  --ld-base-neutro-950: #15171a;
  --ld-base-neutro-900: #17191c;
  --ld-base-neutro-850: #1d1f23;
  --ld-base-neutro-800: #24272c;
  --ld-base-neutro-780: #272a30;
  --ld-base-neutro-750: #2b2e34;
  --ld-base-neutro-700: #2e3238;
  --ld-base-neutro-600: #363a41;
  --ld-base-neutro-400: #6a717b;
  --ld-base-neutro-300: #939aa4;
  --ld-base-neutro-200: #c5c9cf;
  --ld-base-neutro-100: #e6e9ee;
  --ld-base-prata: #a7b4c4;
}

[data-paleta='musgo'] {
  --ld-base-neutro-900: #161916;
  --ld-base-neutro-850: #1b1f1b;
  --ld-base-neutro-800: #222823;
  --ld-base-neutro-780: #252b26;
  --ld-base-neutro-750: #2a312b;
  --ld-base-neutro-700: #2c332d;
  --ld-base-neutro-600: #353d36;
  --ld-base-neutro-400: #6c7669;
  --ld-base-neutro-300: #97a194;
  --ld-base-neutro-200: #c8cec6;
  --ld-base-neutro-100: #e6ebe4;
  --ld-base-prata: #a9bca3;
}
[data-paleta='petroleo'] {
  --ld-base-neutro-900: #13181b;
  --ld-base-neutro-850: #171d21;
  --ld-base-neutro-800: #1e262b;
  --ld-base-neutro-780: #21292f;
  --ld-base-neutro-750: #263037;
  --ld-base-neutro-700: #27323a;
  --ld-base-neutro-600: #303b43;
  --ld-base-neutro-400: #63717b;
  --ld-base-neutro-300: #8e9aa3;
  --ld-base-neutro-200: #c3ccd2;
  --ld-base-neutro-100: #e3e9ed;
  --ld-base-prata: #9fb8c8;
}

:root, :host {
  --ld-base-branco-04: #ffffff0a;
  --ld-base-branco-07: #ffffff12;
  --ld-base-branco-09: #ffffff16;
  --ld-base-branco-13: #ffffff22;

  --ld-base-azul-agora: #8fb4dd;
  --ld-base-verde-feito: #79b394;
  --ld-base-ambar: #d6a35c;
  --ld-base-terracota: #c9725f;
  --ld-base-lilas: #c9a7d6;
  --ld-base-azul-hora: #8fa6bf;
  --ld-base-verde-fio: #a9e0c1;
  --ld-base-ambar-aviso: #e0a458;
  --ld-base-azul-avisou: #7fb5e8;

  --ld-base-grupo-fisica: #e0555f;
  --ld-base-grupo-saude: #4fb0a6;
  --ld-base-grupo-ritual: #e08a3c;
  --ld-base-grupo-trabalho: #9d7bea;
  --ld-base-grupo-mente: #3ecf8e;
  --ld-base-grupo-casa: #d9a441;
  --ld-base-grupo-alimentacao: #5c9e3c;
  --ld-base-grupo-social: #4a90d9;
  --ld-base-grupo-pausa: #8a94a6;
  --ld-base-grupo-outros: #6c7a89;

  --ld-base-pagina-home: #8fa8c8;
  --ld-base-pagina-journal: #c1a77c;
  --ld-base-pagina-planner: #c58f98;
  --ld-base-pagina-colecoes: #a592c9;
  --ld-base-pagina-treino: #d39378;

  --ld-esp-1: 2px;
  --ld-esp-2: 4px;
  --ld-esp-3: 6px;
  --ld-esp-4: 8px;
  --ld-esp-5: 10px;
  --ld-esp-6: 12px;
  --ld-esp-7: 16px;
  --ld-esp-8: 22px;

  --ld-raio-mini: 3px;
  --ld-raio-chip: 6px;
  --ld-raio-item: 9px;
  --ld-raio-marcador: 11px;
  --ld-raio-cartao: 12px;
  --ld-raio-balao: 14px;
  --ld-raio-ilha: 22px;
  --ld-raio-palco: 24px;
  --ld-raio-pilula: 999px;

  --ld-fonte: 'Segoe UI', system-ui, -apple-system, sans-serif;
  --ld-fonte-leitura: Georgia, 'Times New Roman', serif;
  --ld-fonte-mono: ui-monospace, Consolas, 'Cascadia Mono', monospace;
  --ld-tam-rotulo: 10px;
  --ld-tam-micro: 11px;
  --ld-tam-meta: 11.5px;
  --ld-tam-pequeno: 12.5px;
  --ld-tam-corpo: 13px;
  --ld-tam-leitura: 14px;
  --ld-tam-titulo-ilha: 15px;
  --ld-tam-titulo: 17px;
  --ld-tam-destaque: 19px;
  --ld-peso-normal: 400;
  --ld-peso-medio: 500;
  --ld-linha-justa: 1.2;
  --ld-linha-media: 1.35;
  --ld-linha-corrida: 1.5;
  --ld-letra-rotulo: 0.14em;
  --ld-letra-rotulo-2: 0.06em;

  --ld-dur-dica: 0.12s;
  --ld-dur-hover: 0.15s;
  --ld-dur-media: 0.25s;
  --ld-dur-deslize: 0.34s;
  --ld-dur-aura: 0.4s;
  --ld-curva-deslize: cubic-bezier(0.3, 0.85, 0.25, 1);
  --ld-curva-saida: ease-out;

  --ld-z-conteudo: 1;
  --ld-z-ilha: 20;
  --ld-z-menu: 30;
  --ld-z-dica: 60;
  --ld-z-flutuante: 1100;
  --ld-z-aviso: 1200;
  --ld-z-tela-cheia: 2000;
}

:root, :host, [data-paleta] {
  --ld-fundo: var(--ld-base-neutro-950);
  --ld-palco: var(--ld-base-neutro-850);
  --ld-superficie: var(--ld-base-neutro-800);
  --ld-superficie-2: var(--ld-base-neutro-780);
  --ld-vidro: color-mix(in srgb, var(--ld-base-neutro-750) 94%, transparent);
  --ld-elevado: var(--ld-base-neutro-750);
  --ld-cartao: var(--ld-base-neutro-700);

  --ld-texto: var(--ld-base-neutro-200);
  --ld-texto-forte: var(--ld-base-neutro-100);
  --ld-texto-suave: var(--ld-base-neutro-300);
  --ld-texto-apagado: var(--ld-base-neutro-400);
  --ld-texto-hora: var(--ld-base-azul-hora);

  --ld-borda: var(--ld-base-neutro-600);
  --ld-borda-vidro: var(--ld-base-branco-09);
  --ld-borda-fina: var(--ld-base-branco-07);
  --ld-realce: var(--ld-base-branco-04);
  --ld-separador: linear-gradient(90deg, transparent, color-mix(in srgb, var(--ld-texto) 18%, transparent), transparent);

  --ld-acento: var(--ld-base-prata);
  --ld-foco-anel: 2px solid var(--ld-acento);

  --ld-agora: var(--ld-base-azul-agora);
  --ld-feito: var(--ld-base-verde-feito);
  --ld-atrasado: var(--ld-base-ambar);
  --ld-importante: var(--ld-base-terracota);
  --ld-pessoa: var(--ld-base-lilas);

  --ld-luz: #ffffff;
  --ld-aura: color-mix(in srgb, var(--ld-luz) 26%, transparent);
  --ld-brilho: 0 0 8px color-mix(in srgb, var(--ld-luz) 55%, transparent);

  --ld-sombra-ilha: 0 16px 30px -14px #000, inset 0 1px 0 var(--ld-base-branco-07);
  --ld-sombra-flutuante: 0 18px 44px rgba(0, 0, 0, 0.5);
  --ld-sombra-dica: 0 6px 16px rgba(0, 0, 0, 0.35);
  --ld-sombra-palco: 0 14px 40px rgba(0, 0, 0, 0.35);
}
```

### `componentes/base.css`

```css
.ld{font:var(--ld-tam-corpo)/var(--ld-linha-corrida) var(--ld-fonte);color:var(--ld-texto);color-scheme:dark;-webkit-font-smoothing:antialiased}
.ld *,.ld *::before,.ld *::after{box-sizing:border-box}
.ld button{font:inherit;color:inherit}
.ld :focus-visible{outline:var(--ld-foco-anel);outline-offset:2px}
.ld .ld-num{font-variant-numeric:tabular-nums}
```

### `componentes/ilha.css`

```css
.ld-ilha{
  --ld-ilha-fundo:var(--ld-vidro);--ld-ilha-borda:var(--ld-borda-vidro);--ld-ilha-raio:var(--ld-raio-ilha);
  --ld-ilha-sombra:var(--ld-sombra-ilha);--ld-ilha-respiro:var(--ld-esp-4) var(--ld-esp-5);
  position:relative;isolation:isolate;display:flex;flex-direction:column;min-width:0;min-height:0;
  padding:var(--ld-ilha-respiro);border:1px solid var(--ld-ilha-borda);border-radius:var(--ld-ilha-raio);
  background:var(--ld-ilha-fundo);box-shadow:var(--ld-ilha-sombra)
}
.ld-ilha--solida{--ld-ilha-fundo:var(--ld-superficie);--ld-ilha-borda:var(--ld-borda);--ld-ilha-sombra:none}
.ld-ilha--leitura{--ld-ilha-fundo:var(--ld-superficie-2);--ld-ilha-borda:var(--ld-borda);--ld-ilha-sombra:none}
.ld-ilha--sem-moldura{--ld-ilha-fundo:transparent;--ld-ilha-borda:transparent;--ld-ilha-sombra:none}
.ld-ilha--justa{--ld-ilha-respiro:var(--ld-esp-3) var(--ld-esp-4)}
.ld-ilha--aura::before{content:'';position:absolute;inset:0;z-index:-1;border-radius:inherit;pointer-events:none;
  background:radial-gradient(130% 34% at 50% 0%,color-mix(in srgb,var(--ld-ilha-aura) 26%,transparent),transparent 72%);
  transition:background var(--ld-dur-aura)}
.ld-ilha--recolhida{flex:none}
```

### `componentes/rotulo.css`

```css
.ld-rotulo{position:relative;flex:none;display:flex;align-items:baseline;gap:var(--ld-esp-4);min-width:0;margin-bottom:var(--ld-esp-3);padding-bottom:5px;
  font-size:var(--ld-tam-rotulo);font-weight:var(--ld-peso-normal);line-height:var(--ld-linha-justa);letter-spacing:var(--ld-letra-rotulo);text-transform:uppercase;color:var(--ld-texto-apagado);white-space:nowrap}
.ld-rotulo::after{content:'';position:absolute;left:-4px;right:-4px;bottom:0;height:1px;background:var(--ld-separador)}
.ld-rotulo--sem-fio::after{display:none}
.ld-rotulo-texto{min-width:0;overflow:hidden;text-overflow:ellipsis}
.ld-rotulo-extra{letter-spacing:var(--ld-letra-rotulo-2);opacity:.8}
.ld-rotulo-acao{margin-left:auto;align-self:center;text-transform:none;letter-spacing:0}
```

### `componentes/botao.css`

```css
.ld-botao{position:relative;display:inline-flex;align-items:center;justify-content:center;gap:var(--ld-esp-3);flex:none;
  border:1px solid transparent;border-radius:var(--ld-raio-item);background:none;color:var(--ld-texto-suave);cursor:pointer;
  font-size:var(--ld-tam-pequeno);font-weight:var(--ld-peso-normal);line-height:1;white-space:nowrap;
  transition:color var(--ld-dur-hover),background var(--ld-dur-hover),border-color var(--ld-dur-hover)}
.ld-botao--m{height:30px;padding:0 var(--ld-esp-6)}
.ld-botao--p{height:24px;padding:0 var(--ld-esp-5);font-size:var(--ld-tam-meta)}
.ld-botao:hover{color:var(--ld-texto);background:var(--ld-realce)}
.ld-botao--ativo{color:var(--ld-texto-forte);background:color-mix(in srgb,var(--ld-acento) 16%,transparent);box-shadow:inset 0 0 0 1px color-mix(in srgb,var(--ld-acento) 28%,transparent)}
.ld-botao--contorno{border-color:var(--ld-borda-fina)}
.ld-botao--contorno:hover{border-color:var(--ld-borda-vidro)}
.ld-botao--pilula{border-color:var(--ld-borda-fina);border-radius:var(--ld-raio-pilula)}
.ld-botao--icone{padding:0;aspect-ratio:1}
.ld-botao--icone.ld-botao--m{height:34px}
.ld-botao--icone.ld-botao--p{height:26px}
.ld-botao:disabled{opacity:.45;cursor:default;background:none;color:var(--ld-texto-suave)}
.ld-botao-atalho{display:none;position:absolute;right:2px;bottom:1px;padding:0 3px;border:1px solid var(--ld-borda);border-radius:var(--ld-raio-mini);
  background:var(--ld-base-neutro-900);color:var(--ld-texto-apagado);font:9px/1.3 var(--ld-fonte)}
[data-alt] .ld-botao-atalho{display:block}
```

### `componentes/icone.css`

```css
.ld-icone{flex:none;display:block}
.ld-icone--apagado{opacity:.55}
```

### `componentes/dica.css`

```css
.ld-dica{position:relative;display:inline-flex}
.ld-dica-balao{position:absolute;z-index:var(--ld-z-dica);padding:4px 9px;border:1px solid var(--ld-borda);border-radius:var(--ld-raio-chip);
  background:var(--ld-elevado);color:var(--ld-texto);font:var(--ld-tam-meta)/var(--ld-linha-media) var(--ld-fonte);text-align:left;white-space:nowrap;
  box-shadow:var(--ld-sombra-dica);opacity:0;pointer-events:none;transition:opacity var(--ld-dur-dica)}
.ld-dica-balao small{display:block;color:var(--ld-texto-apagado);font-size:10.5px}
.ld-dica:hover>.ld-dica-balao,.ld-dica:focus-within>.ld-dica-balao{opacity:1;transition-delay:.25s}
.ld-dica--direita>.ld-dica-balao{left:calc(100% + 10px);top:50%;transform:translateY(-50%)}
.ld-dica--esquerda>.ld-dica-balao{right:calc(100% + 10px);top:50%;transform:translateY(-50%)}
.ld-dica--baixo>.ld-dica-balao{top:calc(100% + 7px);left:50%;transform:translateX(-50%)}
.ld-dica--cima>.ld-dica-balao{bottom:calc(100% + 7px);left:50%;transform:translateX(-50%)}
```

### `componentes/flutuante.css`

```css
.ld-flutuante{position:fixed;z-index:var(--ld-z-flutuante);width:max-content;max-width:calc(100vw - 16px);max-height:calc(100vh - 16px);overflow:auto;
  padding:var(--ld-esp-4);column-gap:20px;border:1px solid var(--ld-borda);border-radius:var(--ld-raio-balao);background:var(--ld-elevado);
  box-shadow:var(--ld-sombra-flutuante);font-size:var(--ld-tam-pequeno);scrollbar-width:thin}
.ld-flutuante-grupo{break-inside:avoid;margin-bottom:var(--ld-esp-4)}
.ld-flutuante-grupo:last-child{margin-bottom:0}
.ld-flutuante-titulo{display:flex;align-items:center;gap:var(--ld-esp-3);padding:2px 6px;font-size:var(--ld-tam-rotulo);letter-spacing:.09em;text-transform:uppercase;color:var(--ld-texto-apagado);white-space:nowrap}
.ld-flutuante-titulo i{flex:none;width:7px;height:7px;border-radius:50%}
.ld-flutuante-item{display:flex;align-items:center;gap:var(--ld-esp-4);width:100%;height:28px;padding:0 9px;border:0;border-radius:7px;background:none;color:var(--ld-texto);
  font-size:var(--ld-tam-pequeno);text-align:left;white-space:nowrap;cursor:pointer;transition:background var(--ld-dur-hover)}
.ld-flutuante-item:hover,.ld-flutuante-item:focus-visible{background:var(--ld-realce);outline:none}
.ld-flutuante-item:disabled{opacity:.45;cursor:default}
```

### `componentes/areaRolavel.css`

```css
.ld-rola{flex:1 1 auto;min-height:0;min-width:0;overflow:auto;overscroll-behavior:contain;scrollbar-width:thin;scrollbar-color:var(--ld-base-branco-13) transparent}
.ld-rola--esmaecer{mask-image:linear-gradient(transparent,#000 10px,#000 calc(100% - 10px),transparent);-webkit-mask-image:linear-gradient(transparent,#000 10px,#000 calc(100% - 10px),transparent)}
```

### `componentes/linhaTarefa.css`

```css
.ld-tarefa{
  --ld-tarefa-bolinha:17px;--ld-tarefa-col-hora:34px;--ld-tarefa-vao:8px;--ld-tarefa-vao-nome:8px;--ld-tarefa-fonte:var(--ld-tam-corpo);--ld-tarefa-detalhe:12px;
  display:grid;grid-template-columns:var(--ld-tarefa-bolinha) var(--ld-tarefa-col-hora) minmax(0,1fr);column-gap:var(--ld-tarefa-vao);align-items:start;
  padding:5px 4px 5px 0;font-size:var(--ld-tarefa-fonte);line-height:var(--ld-linha-media);font-weight:var(--ld-peso-normal)}
.ld-tarefa-bolinha{width:var(--ld-tarefa-bolinha);height:var(--ld-tarefa-bolinha);border-radius:50%;border:1.6px solid var(--ld-texto-suave);cursor:pointer}
.ld-tarefa-hora{padding-top:2px;color:var(--ld-texto-hora);font-size:var(--ld-tam-meta);text-align:left}
.ld-tarefa-titulo{min-width:0;padding-left:var(--ld-tarefa-vao-nome);color:var(--ld-texto);overflow-wrap:anywhere}
.ld-tarefa-titulo small{display:block;font-size:var(--ld-tarefa-detalhe);color:var(--ld-texto-apagado)}
.ld-tarefa--importante .ld-tarefa-titulo::before{content:'!';margin-right:2px;color:var(--ld-importante)}
.ld-tarefa--atrasada .ld-tarefa-hora{color:color-mix(in srgb,var(--ld-atrasado) 75%,var(--ld-texto-suave))}
.ld-tarefa--atrasada .ld-tarefa-bolinha{border:1.6px dashed color-mix(in srgb,var(--ld-atrasado) 70%,transparent)}
.ld-tarefa--feita{padding:2px 4px 2px 0;font-size:12px;opacity:.62}
.ld-tarefa--feita .ld-tarefa-bolinha{border:0;height:auto;color:var(--ld-feito);font-size:14px;line-height:20px;text-align:center}
.ld-tarefa--feita .ld-tarefa-bolinha::after{content:'✓'}
.ld-tarefa--feita .ld-tarefa-hora{padding-top:0}

.ld-tarefa-hora{position:relative}
.ld-tarefa-sino{position:absolute;left:calc(100% + (var(--ld-tarefa-vao) + var(--ld-tarefa-vao-nome) - 10px) / 2);top:3px;width:10px;height:10px;color:inherit;line-height:0}
.ld-tarefa-sino svg{width:10px;height:10px;display:block}
.ld-tarefa-relogio{display:inline-flex;padding:0;margin:0;border:0;background:none;color:var(--ld-texto-apagado);cursor:pointer;opacity:0;transition:opacity .15s}
.ld-tarefa-relogio svg{width:12px;height:12px}
.ld-tarefa:hover .ld-tarefa-relogio,.ld-tarefa-relogio:focus-visible{opacity:1}
.ld-tarefa-relogio:hover{color:var(--ld-texto-hora)}
.ld-tarefa-hora-campo{display:flex;flex-direction:column;gap:4px;padding:6px}
.ld-tarefa-hora-campo input{width:120px;padding:5px 8px;border:1px solid var(--ld-borda);border-radius:var(--ld-raio-pequeno,8px);background:transparent;color:var(--ld-texto-forte);font:inherit;font-size:var(--ld-tam-corpo);outline:0}
.ld-tarefa-hora-campo input:focus{border-color:var(--ld-acento)}
.ld-tarefa-hora-campo small{font-size:var(--ld-tam-micro);color:var(--ld-texto-apagado)}
```

### `componentes/fioDeLuz.css`

```css
.ld-fio{--ld-fio-cor:var(--ld-luz);--ld-fio-espessura:2px;--ld-fio-brilho:8px;--ld-fio-ponto:8px;
  position:relative;display:flex;align-items:center;gap:var(--ld-esp-4);color:var(--ld-fio-cor)}
.ld-fio--v{flex-direction:column;height:100%}
.ld-fio-ponto{flex:none;width:var(--ld-fio-ponto);height:var(--ld-fio-ponto);border-radius:50%;background:var(--ld-fio-cor);
  box-shadow:0 0 var(--ld-fio-brilho) var(--ld-fio-cor),0 0 calc(var(--ld-fio-brilho) * 2) color-mix(in srgb,var(--ld-fio-cor) 55%,transparent)}
.ld-fio-rotulo{flex:none;font-size:var(--ld-tam-corpo);font-weight:var(--ld-peso-medio);
  text-shadow:0 0 calc(var(--ld-fio-brilho) * .6) color-mix(in srgb,var(--ld-fio-cor) 45%,transparent)}
.ld-fio-linha{flex:1;text-decoration:none;border-radius:2px;box-shadow:0 0 var(--ld-fio-brilho) color-mix(in srgb,var(--ld-fio-cor) 60%,transparent)}
.ld-fio--h .ld-fio-linha{height:var(--ld-fio-espessura);background:linear-gradient(90deg,var(--ld-fio-cor),transparent)}
.ld-fio--v .ld-fio-linha{width:var(--ld-fio-espessura);background:linear-gradient(180deg,transparent,var(--ld-fio-cor) 18%,var(--ld-fio-cor) 82%,transparent)}
```

### `componentes/anelAgora.css`

```css
.ld-anel{--ld-agora-cor:var(--ld-agora);position:relative;display:block;width:40px;height:40px;flex:none;color:var(--ld-texto)}
.ld-anel-svg{position:absolute;left:0;top:0;overflow:visible;pointer-events:none}
.ld-anel-fundo{fill:color-mix(in srgb,var(--ld-agora-cor) 12%,transparent);stroke:none}
.ld-anel-trilho{fill:none;stroke:color-mix(in srgb,var(--ld-agora-cor) 26%,transparent);stroke-width:2.5px}
.ld-anel-volta{fill:none;stroke:var(--ld-agora-cor);stroke-width:2.5px;stroke-linecap:butt}
.ld-anel-icone{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-size:18px;line-height:1}
.ld-anel-tempo{position:absolute;left:0;top:43px;width:40px;line-height:12px;text-align:center;font-size:10px;font-weight:var(--ld-peso-medio);white-space:nowrap}
.ld-anel--pausado .ld-anel-trilho,.ld-anel--vazio .ld-anel-trilho{stroke:color-mix(in srgb,var(--ld-texto-apagado) 40%,transparent)}
.ld-anel--pausado .ld-anel-volta{stroke:var(--ld-texto-apagado)}
.ld-anel--pausado .ld-anel-fundo,.ld-anel--vazio .ld-anel-fundo{fill:color-mix(in srgb,var(--ld-texto) 5%,transparent)}
.ld-anel--pausado .ld-anel-icone{filter:grayscale(1);opacity:.55}
.ld-anel--pausado .ld-anel-tempo{color:var(--ld-texto-suave)}
.ld-anel--vazio .ld-anel-icone{color:var(--ld-texto-suave)}
```

### `componentes/barraMenu.css`

```css
.ld-menu{position:relative;display:flex;flex:1;align-items:center;min-width:0;padding:0 8px;border:1px solid transparent;border-radius:var(--ld-raio-ilha)}
.ld-menu-fila{position:relative;z-index:1;display:flex;flex:1;align-items:center;gap:2px;min-width:0}
.ld-menu-marcador{position:absolute;z-index:0;pointer-events:none;opacity:0;border-radius:11px;
  background:color-mix(in srgb,var(--ld-acento) 16%,transparent);box-shadow:inset 0 0 0 1px color-mix(in srgb,var(--ld-acento) 28%,transparent);
  transition:top var(--ld-dur-deslize) var(--ld-curva-deslize),left var(--ld-dur-deslize) var(--ld-curva-deslize),width var(--ld-dur-deslize) var(--ld-curva-deslize),
    height var(--ld-dur-deslize) var(--ld-curva-deslize),opacity .2s}
.ld-menu .ld-menu-item{position:relative;z-index:1;display:flex;flex:none;align-items:center;justify-content:center;width:44px;height:44px;padding:0;border:0;border-radius:14px;
  background:none;color:var(--ld-texto-suave);cursor:pointer;text-decoration:none;font:inherit;
  transition:color var(--ld-dur-hover),background var(--ld-dur-hover),opacity var(--ld-dur-media)}
.ld-menu .ld-menu-item>svg,.ld-menu-item>.ld-menu-icone>svg{display:block;flex:none}
.ld-menu .ld-menu-item:hover,.ld-menu .ld-menu-item--aberto{color:var(--ld-texto);background:color-mix(in srgb,var(--ld-texto) 7%,transparent)}
.ld-menu .ld-menu-item--ativo{color:var(--ld-texto)}
.ld-menu .ld-menu-item--estreito{width:30px}
.ld-menu .ld-menu-item--estreito:hover,.ld-menu-item--estreito.ld-menu-item--aberto{background:color-mix(in srgb,var(--ld-texto) 7%,transparent)}
.ld-menu .ld-menu-item:focus-visible{outline:var(--ld-foco-anel);outline-offset:-2px}
.ld-menu-espaco{flex:1 1 auto;min-width:2px}
.ld-menu-contador{position:absolute;right:4px;top:3px;display:flex;align-items:center;justify-content:center;min-width:14px;height:14px;padding:0 3px;border-radius:7px;
  background:var(--ld-acento);color:var(--ld-palco);font-size:9px;font-weight:var(--ld-peso-medio);line-height:1;box-shadow:0 0 0 2px var(--ld-elevado)}
.ld-menu-atalho{display:none;position:absolute;right:2px;bottom:1px;padding:0 3px;border:1px solid var(--ld-borda);border-radius:var(--ld-raio-mini);
  background:var(--ld-base-neutro-900);color:var(--ld-texto-apagado);font:9px/1.3 var(--ld-fonte)}
.ld-menu--atalhos .ld-menu-atalho,.ld-menu.is-alt .ld-menu-atalho{display:block}
.ld-menu-dica{position:absolute;left:50%;top:calc(100% + 10px);transform:translateX(-50%);z-index:var(--ld-z-dica);padding:4px 9px;border:1px solid var(--ld-borda);
  border-radius:var(--ld-raio-chip);background:var(--ld-elevado);color:var(--ld-texto);font:var(--ld-tam-meta)/1.35 var(--ld-fonte);white-space:nowrap;
  opacity:0;pointer-events:none;box-shadow:var(--ld-sombra-dica);transition:opacity var(--ld-dur-dica)}
.ld-menu .ld-menu-item:hover>.ld-menu-dica{opacity:1}
```

### `componentes/relogio.css`

```css
.ld-relogio{--ld-relogio-cor:var(--ld-texto-forte);display:flex;flex-direction:column;justify-content:center;color:var(--ld-texto)}
.ld-relogio-data{display:block;margin:0 0 1px;font-size:10px;line-height:1.5;letter-spacing:.12em;text-transform:uppercase;white-space:nowrap;color:var(--ld-texto-apagado)}
.ld-relogio-tempo{color:var(--ld-relogio-cor);letter-spacing:.04em;font-weight:var(--ld-peso-medio)}
.ld-relogio-tempo b{font-weight:inherit}
.ld-relogio-hora{display:block;font-size:40px;line-height:1;letter-spacing:-.02em;font-weight:var(--ld-peso-medio);white-space:nowrap}
```

### `componentes/relogioAgora.css`

```css
.ld-relogio-agora{--ld-agora-cor:var(--ld-agora);position:relative;display:block;box-sizing:border-box;padding:5px 14px 5px 12px;border:1.5px solid var(--ld-agora-cor);border-radius:14px;color:var(--ld-texto);text-align:left;box-shadow:0 0 10px color-mix(in srgb,var(--ld-agora-cor) 45%,transparent),inset 0 0 12px color-mix(in srgb,var(--ld-agora-cor) 14%,transparent)}
.ld-relogio-agora--pausado,.ld-relogio-agora--vazio{border-color:color-mix(in srgb,var(--ld-texto-apagado) 70%,transparent);box-shadow:none}
.ld-relogio-agora-miolo{display:flex;flex-direction:column;justify-content:center}
.ld-relogio-agora-topo{display:flex;align-items:baseline;justify-content:space-between;gap:4px;width:0;min-width:100%;font-size:10px;line-height:1.4;white-space:nowrap;overflow:hidden}
.ld-relogio-agora-data{flex:0 1 auto;min-width:0;overflow:hidden;text-overflow:ellipsis;font-size:10px;letter-spacing:.06em;text-transform:uppercase;color:var(--ld-texto-suave)}
.ld-relogio-agora-tempo{flex:none;font-size:10px;letter-spacing:.02em;font-weight:var(--ld-peso-medio);color:color-mix(in srgb,var(--ld-agora-cor) 80%,#fff)}
.ld-relogio-agora--pausado .ld-relogio-agora-tempo{color:var(--ld-texto-apagado)}
.ld-relogio-agora-hora{display:block;font-size:36px;line-height:1;letter-spacing:-.02em;font-weight:var(--ld-peso-medio);white-space:nowrap}
.ld-relogio-agora-pe{display:block;width:0;min-width:100%;margin-top:2px;font-size:11px;line-height:1.3;white-space:nowrap;overflow:hidden}
.ld-relogio-agora-pe em{display:block;font-style:normal;overflow:hidden;text-overflow:ellipsis;text-align:center;color:color-mix(in srgb,var(--ld-agora-cor) 80%,#fff)}
.ld-relogio-agora--pausado .ld-relogio-agora-pe em{color:var(--ld-texto-apagado)}
.ld-relogio-agora-icone{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;color:var(--ld-agora-cor);filter:drop-shadow(0 0 8px var(--ld-agora-cor));font-size:34px;line-height:1}
.ld-relogio-agora-icone svg{width:38px;height:38px}
.ld-relogio-agora--modo-microfone .ld-relogio-agora-miolo{visibility:hidden}
.ld-relogio-agora--modo-microfone{border-color:var(--ld-agora-cor);box-shadow:0 0 14px color-mix(in srgb,var(--ld-agora-cor) 60%,transparent),inset 0 0 14px color-mix(in srgb,var(--ld-agora-cor) 18%,transparent)}
.ld-relogio-agora--modo-atividade .ld-relogio-agora-miolo{filter:blur(5px);opacity:.35}
.ld-relogio-agora--modo-atividade{border-color:var(--ld-agora-cor);box-shadow:0 0 16px color-mix(in srgb,var(--ld-agora-cor) 65%,transparent),inset 0 0 16px color-mix(in srgb,var(--ld-agora-cor) 20%,transparent)}
.ld-relogio-agora--solene{transition:border-color 1.6s cubic-bezier(.4,0,.2,1),box-shadow 1.6s cubic-bezier(.4,0,.2,1)}
.ld-relogio-agora--solene .ld-relogio-agora-miolo{transition:filter 1.4s cubic-bezier(.4,0,.2,1),opacity 1.4s cubic-bezier(.4,0,.2,1)}
.ld-relogio-agora-icone--entra{animation:ld-agora-icone-entra 1.4s cubic-bezier(.22,.61,.36,1) both}
.ld-relogio-agora-icone--sai{animation:ld-agora-icone-sai 1.6s cubic-bezier(.55,0,.45,1) both}
@keyframes ld-agora-icone-entra{from{opacity:0;transform:scale(.82);filter:blur(6px) drop-shadow(0 0 0 transparent)}to{opacity:1;transform:none;filter:blur(0) drop-shadow(0 0 8px var(--ld-agora-cor))}}
@keyframes ld-agora-icone-sai{from{opacity:1;transform:none;filter:blur(0) drop-shadow(0 0 8px var(--ld-agora-cor))}to{opacity:0;transform:scale(1.05);filter:blur(6px) drop-shadow(0 0 0 transparent)}}
```

### `componentes/balao.css`

```css
.ld-balao-titulo{margin-bottom:4px;font-size:var(--ld-tam-rotulo);letter-spacing:.06em;text-transform:uppercase;color:var(--ld-texto-apagado)}
.ld-balao-linha{display:flex;align-items:center;gap:7px;flex-wrap:wrap}
.ld-balao-linha+.ld-balao-linha{margin-top:3px}
.ld-balao-icone{display:inline-flex;line-height:0;color:var(--ld-balao-cor,currentColor)}
.ld-balao-ponto{flex:none;width:8px;height:8px;border-radius:50%;background:var(--ld-balao-cor,var(--ld-texto-suave))}
.ld-balao-hora{font-variant-numeric:tabular-nums;color:var(--ld-texto-suave)}
.ld-balao-nome{font-weight:var(--ld-peso-medio)}
.ld-balao-lado{margin-left:auto;font-size:11px;color:var(--ld-texto-apagado)}
.ld-balao-nota{font-size:11px;color:var(--ld-texto-apagado)}
```

### `componentes/checkpoint.css`

```css
.ld-checkpoint{--ld-checkpoint-cor:var(--ld-texto-apagado);--ld-checkpoint-lado:24px;position:relative;display:inline-flex;align-items:center;flex:none;padding:0;border:0;background:none;color:var(--ld-checkpoint-cor);cursor:pointer;transition:opacity .3s,transform .3s}
.ld-checkpoint-caixa{position:relative;display:inline-grid;place-items:center;flex:none;width:var(--ld-checkpoint-lado);height:var(--ld-checkpoint-lado);border-radius:50%;color:var(--ld-checkpoint-cor)}
.ld-checkpoint:hover .ld-checkpoint-caixa{filter:brightness(1.3)}
.ld-checkpoint:focus-visible{outline:1px solid var(--ld-checkpoint-cor);outline-offset:2px;border-radius:50%}
.ld-checkpoint-feito{opacity:.3}
```

### `componentes/aviso.css`

```css
.ld-aviso{position:fixed;bottom:var(--ld-aviso-baixo,26px);z-index:var(--ld-z-aviso);font-family:var(--ld-fonte);color:var(--ld-texto);opacity:0;pointer-events:none;
  transition:opacity var(--ld-dur-media),transform var(--ld-dur-media)}
.ld-aviso--visivel{opacity:1}
.ld-aviso--pilula{left:50%;transform:translateX(-50%);padding:7px 16px;border:1px solid var(--ld-borda);border-radius:var(--ld-raio-pilula);background:var(--ld-elevado);
  box-shadow:var(--ld-sombra-dica);font-size:var(--ld-tam-pequeno)}
.ld-aviso--cartao{left:var(--ld-aviso-esquerda,350px);transform:translateY(-4px);padding:7px 12px;border:1px solid var(--ld-borda);border-radius:var(--ld-raio-item);
  background:var(--ld-elevado);box-shadow:var(--ld-sombra-dica);font-size:12px}
.ld-aviso--cartao.ld-aviso--visivel{transform:none}
.ld-aviso--mono{font-family:var(--ld-fonte-mono);font-size:11.5px;color:var(--ld-feito)}
```

### `componentes/editorTextoCorrido.css`

```css
.ld-etc{position:relative;display:flex;min-height:0;font:14px/1.7 var(--ld-fonte-mono);color:var(--ld-texto)}
.ld-etc-fundo,.ld-etc-campo{margin:0;padding:18px 26px;font:inherit;letter-spacing:0;tab-size:2;white-space:pre-wrap;overflow-wrap:break-word;word-break:normal;box-sizing:border-box}
.ld-etc-fundo{position:absolute;inset:0;overflow:hidden;pointer-events:none;color:var(--ld-texto)}
.ld-etc-campo{position:relative;flex:1;width:100%;resize:none;border:0;outline:0;background:transparent;color:transparent;caret-color:var(--ld-texto-forte);overflow:auto}
.ld-etc-campo::selection{background:color-mix(in srgb,var(--ld-acento) 30%,transparent);color:transparent}
.ld-etc-chip{color:inherit}
.ld-etc-ex{position:relative}
.ld-etc-sino{position:absolute;left:50%;top:50%;width:.78em;height:.78em;transform:translate(-50%,-52%);color:var(--ld-acento)}
.ld-etc-rabo{position:relative}
.ld-etc-fantasma{color:transparent}
.ld-etc-menor{position:absolute;left:0;bottom:.08em;font-size:.8em;line-height:1;color:var(--ld-texto-suave);white-space:nowrap}
```
