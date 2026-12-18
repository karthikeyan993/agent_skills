# Agent skills from Jane Street

A collection of skills for AI agents and chatbots.
Each skill is a directory containing a `SKILL.md` file
with instructions for the agent.

## Skills

- **socratic-tutor** — turns an LLM into a strict personal tutor that teaches a
  topic of your choice using the Socratic method: a diagnostic, a skill map with
  levels 0-5, one question at a time, spaced review, and a final assessment.

## This fork

`socratic-tutor` here is adapted from Jane Street's original:

- **Teaching mode by level:** new material (levels 0-1) is taught first with a
  worked example and then checked; Socratic questioning takes over from level 2.
  "I don't know" gets a short lesson instead of more questions.
- **Breadth-first phases:** Foundations (everything to 2/5), Working (3/5, plus
  advanced subskills), Fluent (4/5). A subskill gets 3-6 exchanges per phase, is
  parked if the user is stuck, and each phase ends with a short checkpoint.
- **Visuals:** an optional HTML course page (skill map, Mermaid/SVG diagrams, notes)
  delivered as a hosted page, local file, opt-in HTTP server or terminal ASCII; see
  `socratic-tutor/references/visuals.md`.
- **Saved progress** in `~/.socratic-tutor/<topic>/state.md`.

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
