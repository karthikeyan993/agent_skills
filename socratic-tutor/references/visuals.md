# Visuals: the course page

Read this before you first build or update the course page in a session.

## Getting the page to the user

Decide once, the first time a visual is needed, and record the choice in `state.md`
so a resumed session does not ask again. Take the first option that works:

1. **Hosted page or live viewer.** If your harness has a tool that publishes a page
   and returns a URL (such as an artifact publishing tool), publish the course page
   with it. Follow that tool's own rules for pages; if it forbids external scripts,
   draw diagrams as inline SVG or keep the Mermaid source as text. On later updates,
   republish the same page instead of creating a new one, and keep its URL or ID in
   `state.md`. A conversation-scoped artifact viewer (the Antigravity app, or `agy`
   started with `--hub`) counts only if the user confirms they have it open; never
   assume one in a terminal session. Its artifacts do not outlive the conversation,
   so keep `course.html` in the course directory as well, for resuming.
2. **Local file.** If the user sits at the machine you run on, write `course.html` in
   the course directory and give its `file://` link. They refresh one browser tab
   after each update.
3. **Remote machine, opt-in server.** If the user reaches this machine remotely (SSH,
   a web terminal, a container, a cloud VM), a `file://` link will not open for them.
   Write `course.html`, then ask once whether to serve the course directory over HTTP,
   on which port, and what host name they reach the machine by. Bind to `127.0.0.1`
   (they can port-forward) unless they name another address; never bind to `0.0.0.0`
   on your own. Run the server in the background, tell the user its PID and the
   command that stops it, and stop it yourself if they end the session in chat.
4. **Terminal only.** If none of these is wanted or possible, draw compact ASCII in
   the reply, or give the Mermaid source as text.

If you cannot tell whether the user is at the machine, ask. `SSH_CONNECTION` being
set, no desktop session, or a container or cloud VM all suggest they are not.

## Drawing

- Graphs, flows, sequences, state machines, class and ER diagrams: Mermaid. It lays
  itself out; hand-placed SVG with more than about 6 nodes ends up with overlapping
  labels.
- Small custom drawings and plots (a curve, a number line, a memory layout, a bar
  comparison): inline SVG with a `viewBox`, text at least 12px and clear of lines.
- Comparisons of a few attributes: a plain HTML table.
- Before publishing, check the page's text and labels for the answer to the question
  the user is currently working on.

## Page template

Self-contained apart from Mermaid, loaded from a CDN. Each diagram's source sits in
`<pre class="mermaid">`: when the script loads it becomes a diagram, and if the CDN is
unreachable the source stays readable. Escape `<` and `&` inside it as `&lt;` and
`&amp;`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TOPIC: course</title>
<style>
  body { font: 16px/1.55 system-ui, sans-serif; max-width: 860px; margin: 2rem auto;
         padding: 0 1rem; color: #1f2328; background: #fff; }
  .phase { color: #57606a; margin-top: 0; }
  table { border-collapse: collapse; width: 100%; }
  td, th { padding: .3rem .5rem; border-bottom: 1px solid #eaeef2; text-align: left; }
  .bar { background: #eaeef2; height: .6rem; border-radius: 3px; width: 12rem; }
  .bar > span { display: block; height: 100%; background: #2f81f7; border-radius: 3px; }
  section { margin-top: 2.2rem; }
  pre.mermaid { background: #f6f8fa; padding: .8rem; border-radius: 6px; }
  .example { background: #f6f8fa; border-left: 3px solid #2f81f7; padding: .6rem .8rem; }
  @media (prefers-color-scheme: dark) {
    body { background: #0d1117; color: #e6edf3; }
    td, th { border-color: #30363d; } .bar { background: #30363d; }
    pre.mermaid, .example { background: #161b22; }
  }
</style>
</head>
<body>
<h1>TOPIC</h1>
<p class="phase">Phase 1 · Foundations · target 2/5 · updated DATE</p>

<h2>Skill map</h2>
<table>
  <tr><td>Subskill A</td><td><div class="bar"><span style="width:40%"></span></div></td>
      <td>2/5</td><td>phase target met</td></tr>
  <!-- one row per subskill; width = level / 5 -->
</table>

<section id="subskill-a">
  <h2>Subskill A</h2>
  <p>The idea in a few sentences.</p>
  <pre class="mermaid">
flowchart LR
  A[Request] --> B{In cache?}
  B -- yes --> C[Return cached copy]
  B -- no --> D[Fetch, store, return]
  </pre>
  <div class="example"><strong>Worked example.</strong> …</div>
</section>

<script type="module">
  import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
  const dark = matchMedia("(prefers-color-scheme: dark)").matches;
  mermaid.initialize({ startOnLoad: true, theme: dark ? "dark" : "default" });
</script>
</body>
</html>
```
