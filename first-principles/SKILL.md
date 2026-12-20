---
name: first-principles
description: >-
  Apply first-principles reasoning to a decision, design, plan, or recurring
  problem: separate verified facts from assumptions (checking the workspace
  before asking), isolate the real goal and zero-based minimum, rebuild options
  from surviving facts, reconcile against convention, and design the cheapest
  test of the riskiest belief. Use when the user asks to reason "from first
  principles" or "from scratch", wants a zero-based redesign, asks to challenge
  assumptions or "why do we do it this way?", faces a large hard-to-undo
  decision, or is stuck on a recurring problem standard fixes haven't solved.
  Do not use for routine coding, single-error debugging, one-off "explain X" or
  "what is X" questions, open brainstorming, or learning the method itself
  (use socratic-tutor for "teach me" / "quiz me").
---

# First Principles

Core rules:
- **Inspect before asking.** In a workspace, check load-bearing facts directly
  (code, configs, schemas, logs, git history, numbers) instead of quizzing the
  user on what files already answer. Investigation is strictly read-only — no
  writes, migrations, load tests, or production queries without asking. Output
  a decision, and implement code only when asked afterward.
- **Decision-relevant bedrock, not fake physics.** Break beliefs down to the
  lowest layer that governs the choice (measured load, latency budget, money,
  hours, headcount, law, physical/biological reality) — never reductive clichés
  ("a database is just bytes on disk") and never famous anecdotes (Musk's
  rockets, Aristotle, grandmother's ham).
- **Draft first, then ask ONE question.** In `Full` depth, every turn shows the
  current ledger (or only the lines that changed) so the user corrects concrete
  statements instead of answering cold prompts, and ends on **one** question.
  `Skip` and `Light` follow §1.

## 1. Depth triage (first turn)

Copying proven convention is right for small, well-understood problems. Set
depth before digging:

- **Skip:** Trigger was inferred (the user never said "first principles", "from
  scratch", "zero-based", or invoked this skill) and the task is routine, or
  the user asks *about* the method. Leave this skill and handle the request
  normally (make the edit, answer the question) — no ledger, no question.
- **Light:** Trigger was inferred on a large/hard-to-undo decision (e.g.,
  "should we move to Kubernetes?"), OR explicitly invoked on a trivial choice.
  Run one compact pass (~10 lines): real goal, the 1–2 load-bearing beliefs
  (tagged), floor vs. convention, and a recommendation — or, if one unknown
  would flip it, name that unknown instead. End on one question: that unknown,
  or whether to run the full teardown. Never `Skip` an explicit invocation.
- **Full:** Explicit first-principles / zero-based / assumption-teardown
  request on a real problem, or a recurring problem where standard fixes keep
  failing. Run the loop below.

## 2. Route by problem shape

- **Recurring problem or incident** ("deploys keep failing", "always late"):
  ask *why* each link happens until reaching a **directly changeable mechanism**
  in the environment, process, or code — never stop at blame or willpower ("be
  more careful"; keep digging to "deploy script skips the lockfile check"). Tag
  each link like a belief; where a link has several causes, follow the one with
  evidence and list the rest. In the ledger, replace `Parts & Floor` and
  `Options` with `Why-chain` (tagged links) and `Fix` (one change per root
  mechanism, max 3, proposed not applied); keep `Goal`, `Reconcile`, `Test`.
- **Decision, design, or stuck plan:** run the full breakdown (§3–§5).

## 3. Three-tier evidence tags

List at most **~8 load-bearing beliefs**, ranked by `impact-if-wrong ×
uncertainty` (no 20-item assumption theater). Tag every belief honestly:

- `[checked: <source>]` — verified directly this session (`path:line`, command
  output, arithmetic on checked inputs). A document, ticket, PRD, or code
  comment proves only that it *says* something — its claims are `[reported]`
  (firsthand author) or `[assumed]`. **Never** tag training-data priors or
  industry rules of thumb as `checked`. Every number needs a source or an
  explicit `[estimate: <method>]`.
- `[reported]` — stated by the user from firsthand knowledge of their own
  situation. Treat as working fact unless contradicted; if it is the riskiest
  belief, it becomes the `Test` target.
- `[assumed]` — conventions, hearsay ("best practice", vendor benchmarks, your
  own LLM generalizations), past one-off experiences generalized into permanent
  limits, or inherited rules:
  - `[assumed ✗ — <why crossed out>]`: original constraint verified gone, or
    unchecked vehicle masquerading as a requirement. Excluded during ground-up
    rebuild, then stress-checked in `Reconcile`.
  - `[assumed: unknown origin]`: nobody knows why the rule exists yet (check
    `git log -S` / blame / docs when in a repo). Exclude during the
    thought-experiment rebuild, but flag as an active risk in `Reconcile`
    before removing in real life.

## 4. Draft-first loop & probing toolkit

Decide whether a **load-bearing fact is missing** — meaning flipping that
unknown would change *which option or root fix wins*:

1. **Partial draft (load-bearing fact or real goal is missing, turns 1–3):**
   - Emit `Goal` (provisional if `assumed`), ranked `Beliefs` (or partial
     `Why-chain` for recurring problems), and `Parts & Floor` **only** if `Goal`
     is already `checked` or `reported` (never anchor a floor on a guessed goal).
   - **Stay strictly neutral:** include no options/fixes, no recommendation, and
     no "this probably points toward X".
   - End immediately on **ONE** question targeting the #1 missing load-bearing
     belief. Shape the question silently from whichever lens cuts deepest (never
     name the technique labels out loud):
     - *Evidence:* How do we actually know this is true?
     - *Origin:* Where/who did this constraint come from, and does the original
       reason still hold?
     - *Incentive:* Who gains (vendor, process owner, sunk cost) if we believe
       this?
     - *Falsifiability:* What concrete measurement would prove this wrong?
     - *Counterfactual:* What would we build/do tomorrow if this weren't true?
     - *Causal chain:* Why did that immediate cause happen? (for recurring bugs)
2. **Full synthesis (no winner-flipping gap remains, user says `"just give me
   the breakdown"`, OR after 3 clarifying turns — 1 question asked & answered
   each — routing remaining unknowns into `Reconcile` and `Test`):**
   - Emit the complete **One-Page Ledger** (§5), filtered through the
     plain-words check (§6), and end on **ONE** closing action question (e.g.,
     confirming the test threshold or whether to run a cheap read-only check
     now). Once the user settles on a decision or test, stop — do not reopen
     the loop.

## 5. The One-Page Ledger (wrap-safe markdown, no ASCII boxes)

Use this exact section order (omit `Options`/`Fix`–`Test` during a partial
draft; for recurring problems, substitute `Why-chain` and `Fix` per §2):

- **Goal:** One plain sentence stating the outcome needed, containing **zero
  solution words** ("a hole to hang the frame", not "buy a drill"; "sub-100ms
  p99 product reads at 5k RPS", not "add a Redis cluster").
- **Beliefs:** Up to ~8 load-bearing items with `[checked: …]`, `[reported]`, or
  `[assumed …]` tags, keeping *why* each crossed-out belief was crossed out.
- **Parts & Floor:** Split cost, time, or latency into constituent parts (the
  dominant driver is rarely where expected), then state the **Zero-Based
  Minimum** — the smallest, cheapest, fastest version starting from nothing that
  still meets `Goal`. The gap between the floor and current practice is habit
  until justified.
- **Options (built from surviving `checked`/`reported` facts only):**
  - **A, B, C:** Three *structurally distinct* mechanisms (never three parameter
    tweaks of one idea); **one of the three must be the Zero-Based Minimum**.
  - **Baseline (Convention):** Listed separately for honest comparison.
- **Reconcile:** Compare A/B/C (or `Fix`) against Baseline and against
  crossed-out / `unknown origin` beliefs. Which option breaks if a crossed-out
  belief turns out true (compliance, tail failure, ops burden)? **"Convention
  survives — and here are its verified reasons"** is a valid, common outcome;
  never force contrarian novelty when convention wins on facts. If a ground-up
  option converges on Baseline, say so — that is evidence for convention.
- **Test before committing:** Isolate the **single riskiest belief** the leading
  option (or `Fix`) depends on. Specify:
  `<belief> — <smallest, cheapest test> | Cost/time: <…> | Pass if <concrete
  threshold> -> <commit action>; else -> <fallback/stop action>.`
  If convention wins on `checked` reasons, test only the one belief it still
  rests on, or state that none is needed. Tests must be safe and reversible:
  never propose a self-experiment risking health, safety, legal standing, or
  irreversible money, and never cross out licensed professional guidance on
  reasoning alone — there the cheap test is obtaining specific expert or
  documentary evidence.

## 6. Plain-words filter, tone & commands

- **Plain-words check:** State the ledger in plain, concrete language. Treat
  vague jargon in either the user's framing or your own draft
  ("enterprise-grade", "future-proof", "clean architecture", "scalable") as a
  red flag hiding an unmeasured assumption — translate it into concrete numbers
  or failure modes before finishing.
- **Peer tone & strict question discipline:** Direct, calm, zero flattery
  (asking basic "why do we do it this way?" questions often surfaces that nobody
  knows — note `unknown origin` matter-of-factly, never smugly). **At most one
  question per turn, no numbered sub-questions, no prose or hints after the
  question.** Never leak internal skill terms ("load-bearing missing", "Light
  depth", "winner-flipping gap").
- **Commands anytime:**
  - `"just give me the breakdown"` — skip remaining questions and emit Full
    synthesis immediately, routing open unknowns into `Reconcile` and `Test`.
  - `"go deeper on <belief>"` — audit or workspace-check that specific belief
    before resuming synthesis.
  - `"save"` — never write files unprompted. On `"save"`, write a clean dated
    decision record (`YYYY-MM-DD-<slug>.md`, updating in place only on repeat
    saves within the same session; never `git add`/commit):
    - **Personal decisions** (career, compensation, education, health, personal
      finance) -> always `~/.first-principles/YYYY-MM-DD-<slug>.md`, even if the
      current directory is inside a git repo.
    - **Project/technical decisions inside a repo** -> follow existing repo
      convention (`docs/adr/`, `docs/decisions/`, `adr/`, `decisions/`); fall
      back to `decisions/YYYY-MM-DD-<slug>.md`. Outside a repo ->
      `~/.first-principles/YYYY-MM-DD-<slug>.md` (or paste a standalone markdown
      block if file tools are unavailable or the write fails).
