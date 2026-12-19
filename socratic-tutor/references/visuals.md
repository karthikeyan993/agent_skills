# Visuals: The Editorial Course Board

Read this before first building or updating the course board in a session.

The course board is a single page the learner reads like a book: a calm
serif column, hairline rules, hand-drawn inline SVG figures, and every
unlocked idea lying open on the page. It is a reading companion, not a
dashboard. The reusable starting point is
[course-template.html](course-template.html) in this directory.

## 1. Delivery mode (decide once, record in `state.md`)

Take the first option that fits the user's environment; never ask again on
resume:

1. **Antigravity interactive HTML artifact (preferred when in Antigravity app
   or `agy --hub`):**
   - Only assume an artifact viewer if you are actually running inside one (or
     the user confirms they have it open); never assume one in a plain terminal
     session.
   - Create a standalone side-pane HTML artifact (`course.html` in the artifact
     directory via your native file-creation tool with `UserFacing: true`,
     `RequestFeedback: false`, no `<agent-embed>` since a full course board
     needs full-pane height).
   - **CSP & theming rule for Antigravity artifacts:** External CDNs (like
     jsDelivr/Mermaid) are blocked by CSP; only the allowlisted Tailwind script
     is permitted:
     `<script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>`.
     The editorial template needs no script at all. Never declare local color
     overrides on `:root` inside an Antigravity artifact: delete the
     template's `:root` color tokens, both dark-mode blocks, and the theme
     button, and point the same token names at the host's semantic variables
     so the host controls light and dark:
     ```css
     body {
       --paper: var(--background);  --paper-2: var(--card);
       --ink: var(--foreground);    --ink-head: var(--foreground);
       --ink-2: var(--muted-foreground);
       --ink-3: var(--muted-foreground);
       --rule: var(--card-border);  --rule-strong: var(--card-border);
       --accent: var(--primary);
     }
     ```
     Keep the font, measure, and layout tokens as they are.
   - On updates, overwrite the same artifact file rather than spawning copies.
   - Because conversation artifacts do not outlive the conversation, **also**
     save a self-contained copy (Template B below) to
     `~/.socratic-tutor/<topic-slug>/course.html` so future sessions resume
     seamlessly.
2. **Local standalone file (`file://`):**
   - If the user sits at the machine you run on, write a 100% self-contained
     `~/.socratic-tutor/<topic-slug>/course.html` (Template B below — zero
     external requests, so it works offline and under strict CSP) and give
     its `file://` link. They refresh one browser tab after updates.
3. **Remote machine, opt-in local HTTP server:**
   - If the user reaches this machine over SSH, a web terminal, a container, or
     a cloud VM (`SSH_CONNECTION` set, no desktop session), `file://` will not
     open for them.
   - Write `~/.socratic-tutor/<topic-slug>/course.html`, then ask once whether
     to serve the course directory over HTTP and on which port (suggest `8765`).
   - Bind strictly to `127.0.0.1` unless the user explicitly names another
     address; **never** bind to `0.0.0.0` on your own.
   - Give the browser URL as `http://localhost:<port>/course.html` and the
     port-forward command `ssh -L <port>:127.0.0.1:<port> <host>`.
   - Run the server in the background, report its PID and stop command, and
     shut it down yourself when the user ends the session in chat. If
     background servers are blocked in your harness, give the exact
     `python3 -m http.server <port> --bind 127.0.0.1` command and record in
     `state.md` that the user manages it.
4. **Terminal only:**
   - If none of the above is wanted or possible, draw compact ASCII inline.

If you cannot tell whether the user is local or remote (including if an
environment check fails or is blocked), ask once; never assume local.

## 2. Craft, no-spoiler rules, and update cadence

- **Zero external requests:** no `<script src>`, no webfonts, no diagram
  CDNs (Mermaid, Pele, and the like). Use local system fonts and draw every
  figure as **inline SVG**. The page then renders identically in Antigravity
  artifacts, offline `file://` tabs, and SSH tunnels. JavaScript is optional
  progressive enhancement only (the theme switch); the page must read fully
  with scripts off.
- **Gaze and read — nothing hidden:** every unlocked module lies fully open:
  prose, figures, worked examples, notes, and reading pointers. No
  `<details>`/`<summary>`, tabs, accordions, carousels, modals, "expand"
  buttons, or zoom/pan toolbars. Browser Find-in-Page must reach everything.
- **Match visual form to concept:**
  - Memory layouts, stack/heap pointers, ownership/borrow lifespans, commit
    DAGs, agent loops, state machines, sequence timelines -> inline SVG
    figure (keep to <= 8 primary nodes; split complex flows into steps).
  - Attribute/trade-off comparisons (isolation levels, `PUT` vs `POST`,
    Rust smart pointers) -> a booktabs `<table class="ledger">`.
  - Three to four parallel ideas of equal weight -> the hairline-divided
    `.columns` reading grid.
- **No spoilers (mandatory check before every save):**
  - Inspect every heading, figure label, caption, code example, and note for
    anything that answers — or narrows — the open question in chat.
  - For a concept currently being checked, show only the quiet locked line
    (`<p class="locked">A check on this chapter is open in chat. Notes from it
    will be set here once you have answered.</p>`) and add its notes only
    after the learner answers.
  - Never reuse the check question with renamed variables as a worked example,
    and never set a figure whose labels map the check's scenario.
- **Update cadence:** update when introducing a structural subskill, on level
  changes once the board exists (keeping the ledger and the exact overall %
  in sync with chat), and at checkpoints — not every turn. Omit
  `current focus` markers on the board since they go stale between updates.
- **Living page, frozen copies:** before making any visual, ask how long it
  will stay relevant, and build it in the form that fits:
  - `course.html` is the **living** artifact: one path, rewritten in place
    (never `course-v2.html`, never a new page per concept). Every save
    dates the status line (`<time datetime>`) and adds one line, newest
    first, to the colophon's **revision log**: what opened or moved, and the
    overall % on the right. The log is the learner's history of shifts; it
    obeys the no-spoiler rule (`its check is open in chat` is the most it
    says about a check). `state.md` stays the source of truth; the board is
    its readable face and must match it.
  - Snapshots are **frozen** copies (below). One-off sketches made to answer
    a single turn are **ephemeral**: draw them as ASCII in chat.
  - **Promote, don't discard:** if an ephemeral sketch keeps earning its
    place, set it into the relevant chapter as a proper figure; if its form
    would serve any course, add its CSS to the template and document it here.
  - No live data, scheduled refreshes, or stored per-visit state: the board
    changes only when the learner's evidence changes, and it stays
    zero-network.
- **Cite by number:** chapters (`#ch1`), figures (`#fig-1-2`) and sections
  (`#ledger`, `#colophon`) carry stable ids, and figure numbers are
  self-links. In chat, point at board items by number and deep link
  (`course.html#fig-1-2`) instead of re-drawing them. Never renumber a
  published figure; new ones take the next number.
- **Snapshots (optional):** at level-ups and phase checkpoints, copy the
  freshly saved `course.html` to `snapshots/NN-<label>.html` next to it
  (`00-start.html`, `01-<subskill-slug>-1.html`, `02-phase-1-complete.html`,
  …) and list each snapshot in the colophon. Inside a snapshot, point its own
  link at itself (`00-start.html`), and in a mirror that lives elsewhere use
  an absolute `file://` path so the link still resolves. Snapshots are never
  edited after they are written.

## 3. Course board anatomy (open-flat, in this order)

1. **Running head:** one quiet small-caps line (topic) with a text-only theme
   switch (`Theme: auto → light → dark`) on the right; a hairline below.
2. **Masthead:** small-caps kicker, the topic title set large in the serif, an
   italic byline (source and authors when following a book), a one-to-two
   sentence standfirst, then a single status line
   (`Phase 1 · Foundations, target 2/5 · Overall mastery 20% · Updated …`)
   and a **hairline progress bar**: a 1px track, a 2px accent fill at the
   exact overall %, and a small tick at the phase target (Phase 1 = 40%,
   Phase 2 = 60%, Phase 3 = 80%). No stat cards.
3. **Contents:** a short typeset list — numeral in accent italic, title, and a
   quiet small-caps note on the right (`open`, `locked`, …).
4. **Skill ledger:** one booktabs table (heavy top and bottom rules, hairline
   rows, small-caps column heads, rowgroup headings for `Phase 1` and
   `Joining in Phase 2`). Columns: index, subskill, source chapters, five
   small round pips plus `n/5`, and status in plain italic text (`target
   met`, `in progress`, `parked: <blocker>`, `untested`, `joins in
   Phase 2`). Earned pips are filled accent; phase-target pips get a darker
   ring; Phase 2 rows use dotted rings. Wrap it in
   `<div class="ledger-wrap wide" tabindex="0" role="region" aria-labelledby="…">`.
5. **One chapter per unlocked subskill**, laid open:
   - Opener: small-caps accent label (`Chapter one`), serif `<h2>`, italic
     subtitle naming the source section.
   - **Mental model** (2–4 sentences, ≲150 words of prose), opening with a
     small-caps run-in (`<span class="lead-in">`).
   - **Figure** — a wide inline SVG with an italic caption below
     (`Figure 1.1` in small caps). No figure toolbars.
   - **Worked example** — `<pre><code>` on a faint paper well, followed by a
     sentence on what the trace or output shows.
   - **Note / pitfall** — `<aside class="note">` with a small-caps accent
     run-in label, set in a tonal `--paper-2` well bounded top and bottom by
     hairlines. Never a side stripe.
   - **Further reading** — 1–2 authoritative chapters, RFCs, or official docs
     by real title/section; never fabricate URLs.
   - The locked line, while a check on this chapter is open.
6. **Chapters to come & lab log:** a quiet hairline list of locked chapters
   (title and source only — no previews of upcoming answers) and, when the
   course has labs, one line per lab whose findings will be logged here.
7. **Appendix (optional):** reference tables such as a reading map, in the
   smaller ledger style (`table.ledger.small`); strategy labels as small
   caps, never coloured badges.
8. **Colophon** (`id="colophon"`, listed last in Contents): a heavy rule,
   a sentence on the type, offline build and living-page status, the update
   date, the revision log (`ol.plain`, newest first), and snapshot links.

A misconceptions-cleared log, when useful, is one more chapter-like section
of short paragraphs — never a card wall — and must not leak open checks.

## 4. Template B: the editorial book template (offline / `file://` / SSH)

Start every standalone board from
[course-template.html](course-template.html): copy it to `course.html`,
replace the UPPERCASE placeholders, and delete the sample rows and sections
you do not need. When a course lives inside a project (for example a book
workspace), keep a copy of the template beside the board as
`template.html` so future rebuilds start from the same source.

### Design tokens (exact values used by the template)

```css
:root {
    color-scheme: light dark;
    --paper:       #faf8f3;   /* warm uncoated book paper            */
    --paper-2:     #f1ece2;   /* tonal wells: contents, figures, notes */
    --ink:         #22201d;   /* body text                           */
    --ink-head:    #163047;   /* Prussian ink: h1–h3, figure titles  */
    --ink-2:       #5c5850;   /* secondary text, captions            */
    --ink-3:       #8c8579;   /* tertiary: empty pips, faint marks   */
    --rule:        #ddd6c8;   /* hairline rules                      */
    --rule-strong: #b8afa0;   /* table heads, progress track         */
    --accent:      #9e3a28;   /* muted Venetian red — rubrics/pips   */

    --serif: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua",
             Charter, "Bitstream Charter", Georgia, serif;
    --mono:  ui-monospace, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace;

    --measure: 66ch;          /* prose column                        */
    --wide:    880px;         /* figures, ledgers, gulf grid         */
  }
  @media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
      --paper: #141311; --paper-2: #1d1b18; --ink: #e2ddd4; --ink-head: #d5e2ee;
      --ink-2: #a9a297; --ink-3: #78726a; --rule: #302d28; --rule-strong: #4d4840;
      --accent: #d4876b;
    }
  }
  :root[data-theme="dark"] {
    color-scheme: dark;
    --paper: #141311; --paper-2: #1d1b18; --ink: #e2ddd4; --ink-head: #d5e2ee;
    --ink-2: #a9a297; --ink-3: #78726a; --rule: #302d28; --rule-strong: #4d4840;
    --accent: #d4876b;
  }
:root[data-theme="light"] { color-scheme: light; }
```

Body type: `clamp(1.0625rem, 0.96rem + 0.36vw, 1.1875rem)` serif at
`line-height: 1.7`, old-style proportional figures in prose and lining
tabular figures in tables, kerning and common ligatures on. Headings use the
same serif at weight 600 in deep Prussian heading ink (`--ink-head`), pairing
with Venetian rubric red (`--accent`) on chapter labels and numerals so titles
separate effortlessly from body prose without loud SaaS colors.

### Layout rules

- One centred column at a **66ch** measure; `.wide` elements (figures, the
  ledger, the gulf-style reading grid, appendix tables) break out to
  **880px** through a named-line CSS grid (`full | wide | text`). Margins are
  `1.25rem` minimum on small screens; wide tables and figures scroll inside
  their own wrapper instead of shrinking type below legibility.
- Vertical rhythm & segregation: major sections are separated by a full-wide
  double rule (`hr.break`), openers carry a bottom hairline, and structural
  blocks (Contents, figure plates, notes/asides, ledger group headers) sit in
  quiet tinted paper wells (`--paper-2`) bounded top and bottom by hairline
  rules — clear visual segregation without boxed cards or colored left stripes.

### Anti-patterns (never ship these)

- Coloured left-border callout stripes (`border-left: 3px solid …` on boxes).
- Gradient bars or fills (`linear-gradient`), glow, or box shadows.
- KPI stat cards (rows of boxes with big numbers).
- Pills and badges (rounded coloured labels on rows or headings).
- Card-inside-card borders, rounded panels, dotted blueprint grids.
- Click-to-reveal anything for unlocked content (see §2).
- Figure toolbars (`FIG 1.1` pills, zoom `− 100% +`, Reset, Expand).
- Sans-serif UI type for prose; more than one accent hue.

### Inline SVG figures (Tufte-style)

- `viewBox="0 0 880 H"`, `width` 100%, `role="img"` with `<title>` and
  `<desc>`; give every `id` (titles, markers) a figure-specific prefix.
- Colour and type come from page classes so light and dark both work:
  `.t-name` (20px label), `.t-cap` (12px uppercase, tracked), `.t-sub`
  (14px italic secondary), `.t-faint` (13px italic edge label), `.t-num`
  (accent italic numeral); `.ln` (1.3px secondary stroke), `.ln-ink`
  (1.5px ink stroke), `.node` / `.node-o` (filled / open dot), `.field`
  (paper-2 fill for a quiet region), `.head` (open chevron arrowhead in a
  `<marker markerUnits="userSpaceOnUse">`).
- Thin strokes, small dots for entities, labels set directly on the page
  with breathing room — no rounded flowchart boxes around every label, no
  heavy arrows, at most one quiet `.field` fill per figure.
- Text never smaller than 12px at the 880px design width; compute geometry
  (edge midpoints, arc endpoints, label offsets) rather than eyeballing it,
  and keep ≥ 24px between a label and any line it does not belong to.
- Caption below in the text measure: small-caps figure number as a
  self-link (`<a class="fig-no sc" href="#fig-1-1">`, with `id="fig-1-1"` on
  the `<figure>`), italic title, one plain sentence on how to read it.

## 5. Look before you report

Never report a save from the source alone. Render the page and look at it:

- **Three renders:** light at desktop width, dark (`Theme: dark` or the OS
  setting), and a **390px** phone width. With headless Chrome, for example:
  `chrome --headless=new --hide-scrollbars --window-size=390,2600
  --screenshot=m.png file:///…/course.html` (add `--force-dark-mode` for
  dark), then open each PNG.
- **Check:** headings read clearly above body text; the double rules and
  tonal wells separate sections; no SVG label is clipped or collides with a
  line; at 390px, nothing scrolls sideways except inside a figure plate or
  ledger wrapper; dark mode has no light-only fills.
- Fix what you see and render again, then run the no-spoiler pass (§2) on
  the final file. Only then give the learner the link.
