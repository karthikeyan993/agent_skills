# Agent skills from Jane Street

A collection of skills for AI agents and chatbots.
Each skill is a directory containing a `SKILL.md` file
with instructions for the agent.

## Skills

- **socratic-tutor** — turns an LLM into a strict personal tutor that teaches a
  topic of your choice using the Socratic method: a diagnostic, a skill map with
  levels 0-5, one question at a time, spaced review, and a final assessment.

## This fork

`socratic-tutor` here is adapted from Jane Street's original and tuned for Gemini 4 Neon / Antigravity:

- **Never blindly quiz unknown material:** unfamiliar concepts (levels 0–1 or new sub-concepts) are taught first with a concise mental model, a concrete worked example, and curated pointers to authoritative primary references (books, specs, official docs) before checking; Socratic contradiction-probing takes over once the basics are in. "I don't know" gets clear guidance instead of cold quizzing.
- **Breadth-first phases & calibrated placement:** Foundations (`2/5`), Working (`3/5`, plus advanced subskills), Fluent (`4/5`), and opt-in Mastery (`5/5`). Explicit beginners skip rating ceremony; missed diagnostic probes land at `1/5` to confront misconceptions rather than re-lecturing; unannounced spaced recall is woven every 3–4 teaching exchanges.
- **Interactive HTML course board:** zero-CDN, light/dark editorial course board set like a book — open-flat chapters with nothing behind clicks, a quiet skill ledger with 5-pip meters, hand-drawn inline SVG figures, optional level-up snapshots, and strict no-spoiler guards — delivered as an Antigravity HTML artifact, standalone local `course.html`, opt-in `127.0.0.1` SSH server (`ssh -L`), or terminal ASCII; see `socratic-tutor/references/visuals.md`.
- **Saved progress** in `~/.socratic-tutor/<topic>/state.md` (plus spoiler-free `"save state"` / `"resume from:"`).

Install by symlinking the skill folder, so `git pull` updates every tool:

```bash
git clone https://github.com/karthikeyan993/agent_skills.git ~/Documents/agent_skills
ln -s ~/Documents/agent_skills/socratic-tutor ~/.claude/skills/socratic-tutor  # Claude Code
mkdir -p ~/.agents/skills
ln -s ~/Documents/agent_skills/socratic-tutor ~/.agents/skills/socratic-tutor  # Antigravity (agy, app)
```

## How to use

With a coding agent that supports the common `SKILL.md` format, copy the skill
directory into your agent's skills folder, then ask the agent to use it
("teach me X").

With a plain chatbot, paste the body of the skill's `SKILL.md` into the chat
(or into a custom/system prompt), followed by what you want it to do.

## Contributing

These skills are exported from our internal repository, where we use them day to
day, and we hope it's interesting to share that experience more widely. Since
we're trying to share what _we've_ found to be useful, we're not looking for new
skills or for pull requests that change the text of existing ones. If you've
adapted a skill and it works better for you, that's great, but please keep your
own copy.

Issues are welcome if something doesn't work as described, though we may not be
able to act on all of them.

## Prior art

Teaching by asking questions is the
[Socratic method](https://en.wikipedia.org/wiki/Socratic_method), which is
rather older than LLMs, and there are other tutoring prompts and skills built on
the same idea. Our skill was written internally and isn't knowingly derived from
any other implementation.
