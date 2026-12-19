# Visuals: Interactive HTML Course Board

Read this before first building or updating the course board in a session.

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
     Style surfaces and text with Antigravity semantic variables
     (`bg-[var(--background)]`, `bg-[var(--card)]`,
     `border-[var(--card-border)]`, `text-[var(--foreground)]`,
     `text-[var(--muted-foreground)]`, `text-[var(--primary)]`,
     `var(--success)`, `var(--warning)`, `var(--error)`, `var(--chart-1)`..`6`).
     Never declare local color overrides on `:root` inside an Antigravity
     artifact.
   - On updates, overwrite the same artifact file rather than spawning copies.
   - Because conversation artifacts do not outlive the conversation, **also**
     save a self-contained copy (Template B below) to
     `~/.socratic-tutor/<topic-slug>/course.html` so future sessions resume
     seamlessly.
2. **Local standalone file (`file://`):**
   - If the user sits at the machine you run on, write a 100% self-contained
     `~/.socratic-tutor/<topic-slug>/course.html` (Template B below — zero
     external CDN scripts so it works offline and under strict CSP) and give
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

## 2. Visual craft & strict no-spoiler rules

- **Zero external diagram CDNs:** Draw structural visuals as clean **inline
  SVG** (`<svg viewBox="0 0 720 ...">` with `width="100%"`, legible text
  `>= 12px`, generous padding, crisp arrows/boxes, and theme-aware colors via
  `currentColor` / CSS custom properties). Inline SVG renders identically in
  Antigravity artifacts, offline `file://` tabs, and SSH tunnels with zero
  network failures.
- **Match visual form to concept:**
  - Memory layouts, stack/heap pointers, ownership/borrow lifespans, commit
    DAGs, agent loops, state machines, sequence timelines -> inline SVG
    (keep to <= 8 primary nodes per diagram; split complex flows into steps).
  - Attribute/trade-off comparisons (e.g., isolation levels, `PUT` vs `POST`,
    Rust smart pointers) -> semantic HTML `<table>`.
- **No spoilers (mandatory check before every save):**
  - Inspect every heading, diagram label, code example, and pitfall note for
    anything that answers the open question in chat.
  - For a concept currently being checked, render a locked placeholder card
    (`"Active check in chat — notes unlock after you try it"`) and fill it in
    only after the learner answers.
  - Never reuse the check question with renamed variables as a worked example.
- **Update cadence:** Update when introducing a structural subskill, on level
  changes once the board exists (keeping the skill map and exact overall % in
  sync with chat), and at checkpoints — not every turn. Omit `current focus`
  markers on the board since they go stale between updates.

## 3. Course board anatomy

Include these four clean sections:
1. **Header bar:** Topic title, Phase pill (`Phase 1 · Foundations · target 2/5`),
   Target level, Updated date, and a crisp **Overall Mastery** progress bar +
   exact percentage matching chat.
2. **Skill map board:** Semantic responsive `<table>` (wrapped in
   `<div tabindex="0" role="region" aria-label="Skill map" class="table-wrap">`)
   with 5-pip segmented mastery indicators (`0/5`–`5/5`), status badges
   (`target met`, `in progress`, `parked`, `untested`, `Phase 2`), and brief
   blocker/watch-out notes (for resolved misconceptions or parked blockers
   only).
3. **Subskill reference modules:** Non-exclusive native `<details>` cards with
   an accessible **Expand all / Collapse all** toggle (so multiple modules can
   stay open for comparison and browser Find-in-Page searches inside them;
   **do not** put `<h2>`/`<h3>` inside `<summary>`). Each unlocked module
   contains:
   - **Mental model** (2-4 crisp sentences)
   - **Inline SVG diagram** (when structural)
   - **Worked example** (`<pre><code>` + trace/output)
   - **Idiomatic pattern & pitfall** callout
   - **Further reading** (1-2 authoritative book chapters, RFCs, or official
     docs by real title/section; never fabricate URLs)
4. **Misconceptions cleared / review radar (optional):** Concise log of
   misconceptions already confronted and resolved, without leaking open checks.

## 4. Template B: Self-contained standalone `course.html` (offline / `file://` / SSH)

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">
<title>TOPIC — Course Board</title>
<style>
  :root {
    color-scheme: light dark;
    --bg: #f8fafc; --surface: #ffffff; --surface-alt: #f1f5f9;
    --border: #e2e8f0; --text: #0f172a; --muted: #475569;
    --accent: #2563eb; --accent-soft: #dbeafe;
    --ok: #15803d; --ok-soft: #dcfce7;
    --warn: #b45309; --warn-soft: #fef3c7;
    --code-bg: #0f172a; --code-text: #e2e8f0;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #0b1120; --surface: #111827; --surface-alt: #1e293b;
      --border: #273549; --text: #f1f5f9; --muted: #94a3b8;
      --accent: #60a5fa; --accent-soft: #1e3a5f;
      --ok: #4ade80; --ok-soft: #14532d;
      --warn: #fbbf24; --warn-soft: #451a03;
      --code-bg: #020617; --code-text: #e2e8f0;
    }
  }
  * { box-sizing: border-box; }
  body {
    margin: 0; background: var(--bg); color: var(--text);
    font: 15px/1.6 system-ui, -apple-system, sans-serif;
  }
  .wrap { max-width: 920px; margin: 0 auto; padding: 1.5rem 1rem 3rem; }
  .card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 12px; padding: 1.25rem; margin-bottom: 1.25rem;
  }
  .hero { display: flex; flex-wrap: wrap; gap: 1rem; justify-content: space-between; align-items: center; }
  .hero h1 { margin: 0 0 .25rem; font-size: 1.5rem; letter-spacing: -0.02em; }
  .meta { display: flex; flex-wrap: wrap; gap: .5rem; align-items: center; color: var(--muted); font-size: .875rem; }
  .pill {
    display: inline-block; padding: .15rem .6rem; border-radius: 999px;
    font-size: .78rem; font-weight: 600; background: var(--surface-alt); color: var(--muted);
  }
  .pill.accent { background: var(--accent-soft); color: var(--accent); }
  .pill.ok { background: var(--ok-soft); color: var(--ok); }
  .pill.warn { background: var(--warn-soft); color: var(--warn); }
  .meter-box { min-width: 200px; }
  .meter-row { display: flex; justify-content: space-between; font-size: .85rem; margin-bottom: .3rem; }
  .bar { height: .6rem; border-radius: 999px; background: var(--surface-alt); overflow: hidden; }
  .bar > span { display: block; height: 100%; background: var(--accent); border-radius: 999px; }
  .sec-bar { display: flex; justify-content: space-between; align-items: center; margin: 0 0 .75rem; gap: .75rem; }
  .btn {
    border: 1px solid var(--border); background: var(--surface); color: var(--text);
    border-radius: 8px; padding: .3rem .7rem; font: 600 .8rem/1.2 system-ui, sans-serif; cursor: pointer;
  }
  .btn:hover { background: var(--surface-alt); }
  .table-wrap { overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; font-size: .92rem; }
  th, td { padding: .6rem .5rem; border-bottom: 1px solid var(--border); text-align: left; vertical-align: middle; }
  th { color: var(--muted); font-weight: 600; font-size: .8rem; text-transform: uppercase; letter-spacing: .04em; }
  .pips { display: inline-flex; gap: 4px; vertical-align: middle; }
  .pip { width: 18px; height: 8px; border-radius: 3px; background: var(--surface-alt); border: 1px solid var(--border); }
  .pip.on { background: var(--accent); border-color: var(--accent); }
  .pip.done { background: var(--ok); border-color: var(--ok); }
  details.mod {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 12px; margin-bottom: .9rem; overflow: hidden;
  }
  details.mod > summary {
    padding: .95rem 1.2rem; cursor: pointer; font-weight: 600;
    display: flex; flex-wrap: wrap; align-items: center; gap: .6rem;
    list-style: none;
  }
  details.mod > summary::before { content: "▸"; color: var(--muted); transition: transform .15s; }
  details.mod[open] > summary::before { transform: rotate(90deg); }
  .mod-body { padding: 0 1.2rem 1.2rem; border-top: 1px solid var(--border); }
  .mod-body > *:first-child { margin-top: 1rem; }
  .diagram {
    background: var(--surface-alt); border: 1px solid var(--border);
    border-radius: 8px; padding: .9rem; margin: .9rem 0; overflow-x: auto;
  }
  .diagram svg { display: block; width: 100%; height: auto; max-width: 720px; margin: 0 auto; }
  pre {
    background: var(--code-bg); color: var(--code-text);
    padding: .85rem 1rem; border-radius: 8px; overflow-x: auto;
    font: 13px/1.5 ui-monospace, SFMono-Regular, Menlo, monospace;
  }
  .callout {
    border-left: 3px solid var(--accent); background: var(--surface-alt);
    padding: .7rem .9rem; border-radius: 0 8px 8px 0; margin: .9rem 0;
  }
  .callout.warn { border-left-color: var(--warn); }
  .locked { color: var(--muted); font-style: italic; padding: .5rem 0; margin: 0; }
  .refs { font-size: .88rem; color: var(--muted); margin-top: .8rem; }
  .refs strong { color: var(--text); }
</style>
</head>
<body>
<div class="wrap">
  <header class="card hero">
    <div>
      <h1>TOPIC</h1>
      <div class="meta">
        <span class="pill accent">Phase 1 · Foundations (target 2/5)</span>
        <span>Target: 4/5</span>
        <span>Updated YYYY-MM-DD</span>
      </div>
    </div>
    <div class="meter-box">
      <div class="meter-row"><span>Overall mastery</span><strong>20%</strong></div>
      <div class="bar"><span style="width:20%"></span></div>
    </div>
  </header>

  <section class="card" aria-labelledby="map-heading">
    <h2 id="map-heading" style="margin:0 0 .75rem; font-size:1.05rem;">Skill Map</h2>
    <div class="table-wrap" tabindex="0" role="region" aria-labelledby="map-heading">
      <table>
        <thead>
          <tr><th>Subskill</th><th>Mastery</th><th>Level</th><th>Status</th><th>Notes</th></tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>Subskill A</strong></td>
            <td><span class="pips" aria-hidden="true"><i class="pip done"></i><i class="pip done"></i><i class="pip"></i><i class="pip"></i><i class="pip"></i></span></td>
            <td>2/5</td>
            <td><span class="pill ok">target met</span></td>
            <td>Recall confirmed</td>
          </tr>
          <tr>
            <td><strong>Subskill B</strong></td>
            <td><span class="pips" aria-hidden="true"><i class="pip on"></i><i class="pip"></i><i class="pip"></i><i class="pip"></i><i class="pip"></i></span></td>
            <td>1/5</td>
            <td><span class="pill accent">in progress</span></td>
            <td>—</td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>

  <section id="modules" aria-labelledby="mods-heading">
    <div class="sec-bar">
      <h2 id="mods-heading" style="margin:0; font-size:1.05rem;">Course Modules</h2>
      <button id="toggle-mods" type="button" class="btn" aria-expanded="false">Expand all</button>
    </div>
    <details class="mod" open>
      <summary><span>Subskill A</span><span class="pill ok">2/5</span></summary>
      <div class="mod-body">
        <p>Concise 2-3 sentence mental model.</p>
        <div class="diagram">
          <svg viewBox="0 0 640 120" role="img" aria-label="Diagram description">
            <rect x="20" y="30" width="160" height="56" rx="8" fill="none" stroke="currentColor" stroke-width="1.5"/>
            <text x="100" y="63" text-anchor="middle" fill="currentColor" font-size="13" font-family="system-ui,sans-serif">Step 1</text>
            <line x1="180" y1="58" x2="235" y2="58" stroke="currentColor" stroke-width="1.5"/>
            <polygon points="235,53 245,58 235,63" fill="currentColor"/>
            <rect x="245" y="30" width="160" height="56" rx="8" fill="none" stroke="currentColor" stroke-width="1.5"/>
            <text x="325" y="63" text-anchor="middle" fill="currentColor" font-size="13" font-family="system-ui,sans-serif">Step 2</text>
          </svg>
        </div>
        <pre><code>// Concrete worked example (distinct from check question)</code></pre>
        <div class="callout warn"><strong>Pitfall &amp; idiomatic pattern:</strong> State the trap and the clean fix.</div>
        <div class="refs"><strong>Further reading:</strong> Authoritative Book / Official Docs, Section X.</div>
      </div>
    </details>

    <details class="mod">
      <summary><span>Subskill B</span><span class="pill">1/5</span></summary>
      <div class="mod-body">
        <p class="locked">Active check in chat — notes and diagram unlock after you try it.</p>
      </div>
    </details>
  </section>
</div>
<script>
  const btn = document.getElementById('toggle-mods');
  const mods = () => [...document.querySelectorAll('#modules > details.mod')];
  const sync = () => {
    const allOpen = mods().every(d => d.open);
    btn.setAttribute('aria-expanded', String(allOpen));
    btn.textContent = allOpen ? 'Collapse all' : 'Expand all';
  };
  btn.addEventListener('click', () => {
    const open = btn.getAttribute('aria-expanded') !== 'true';
    mods().forEach(d => { d.open = open; });
    sync();
  });
  document.getElementById('modules').addEventListener('toggle', sync, true);
  sync();
</script>
</body>
</html>
```
