---
name: cofndr-idea-to-mvp
description: cofndr Idea-to-MVP skill - capture one idea as an Idea Note (your own idea via six framing questions, or mine real Reddit pains), then ask whether it is a real startup idea or a practice build. Startup ideas get the Ruthless Mentor evaluation (EXACTLY 3 brutal iterations); practice builds get a lightweight MVP lock instead. Ends with the MVP locked and 5 polished markdown documents. Use when I share an idea or say "idea notes", "evaluate my idea", "ruthless mentor", "lock the MVP", or "idea to MVP".
---

# bp-01-idea — Idea Notes → Evaluation → MVP Lock

Take ONE raw software/AI idea from a vague spark to a locked MVP. Only ever work on
one idea at a time — if the user gives several, make them pick one first.

Flow: **Part 1** Idea Notes → **Part 2** startup-or-practice question → **Part 3A**
Ruthless Mentor evaluation (startup mode) or **Part 3B** lightweight MVP lock
(practice mode) → documents → handoff to `bp-02-project-setup`.

## Before you start (resume protocol)

1. Look for `docs/practice-progress.md` (working directory, a `docs/` subfolder, or
   the docs repo). If the user is brand new, it won't exist — create it from the
   template in the Appendix once you know the rough project/idea name (use "TBD"
   placeholders freely). **Docs-home guard:** if the working directory is an
   unrelated existing project (a git repo or codebase that isn't this practice's
   home), do NOT create the progress file or `docs/` there — ask the user where the
   practice should live, suggest a fresh standalone TEMPORARY practice folder named
   after the idea, and record it as `Docs folder:`. **No GitHub in this skill:** the
   temp folder is the only home for everything bp-01 produces; orgs, repos, and
   name finalization all wait until the MVP is locked and the user proceeds to
   bp-02.
2. If it exists, read `Mode` and the checkboxes, tell the user where they stand, and
   confirm the resume point: Idea Notes done but MVP not locked → resume at Part 2 or
   3. Everything here done → point them to the next unchecked item and its skill.
3. The user can always override — redo a step, or jump ahead.
4. Work one part at a time. After each part: update the progress file
   (`- [x] <item> — done <date>`, bump `Updated:`), summarize what was produced, and
   **ask before continuing** ("Continue to <next>? Or stop here?" — use
   AskUserQuestion if available). If they stop, tell them how to resume: *invoke
   bp-01-idea again (or say "continue builders practice") — it picks up where you
   left off.*

## Part 1 — Idea Notes

Ask which path fits (skip the question if it's obvious from what they wrote):
- **Path A — "I have an idea"**: they describe it in their own words.
- **Path B — "Find me an idea"**: mine real pains from Reddit in an area of interest.

### Path A — their own idea (six framing questions)

The idea note = the raw idea (2–3 lines) + answers to six framing questions:

1. **Target User** — Who is this for - one specific person or role?
2. **Core Problem** — What is the one problem or frustration this person faces?
3. **Trigger Moment** — When does this problem usually show up?
4. **Success Moment** — If this worked perfectly, what would success look like for them? (No features - just intent.)
5. **Simplest Help** — What is the simplest thing that could help in that moment?
6. **Out of Scope** — What is one thing we are clearly NOT building today?

Procedure:
- Extract answers already clearly given — do NOT re-ask what is already specific.
- Ask ONLY the missing questions, all in one message.
- **Vagueness gate — do not let weak answers through.** Specificity bar:
  - Target User: not "small businesses" — "a solo founder running paid ads for their own ecommerce store". One person or role, not a segment.
  - Core Problem: ONE frustration, not a list. The thing they'd actually complain about.
  - Trigger Moment: what's happening right before the pain hits — a meeting, a deadline, a handoff.
  - Success Moment: the moment of relief — what can they now do, skip, or stop worrying about. Reject feature descriptions.
  - Simplest Help: the smallest possible intervention — one nudge, one summary, one shortcut. Reject anything that sounds like a product suite.
  - Out of Scope: a named, tempting thing explicitly left out.
- Max 2 poke rounds per question — after that, take the best answer and mark it
  "Needs sharpening" in the note.

### Path B — mine Reddit for real pain

Ask for their **area of interest**, then research Reddit and related public
discussions (use web search if available) for real pains, repeated complaints, unmet
needs, manual work, broken workflows, and gaps in existing tools. Produce **at least
5 options**, each framed as a possible AI tool / AI system / AI workflow / copilot /
agent / extension / software product — never generic business, service, content, or
course ideas.

Output each option in EXACTLY this format:

```
OPTION N
Idea Name: [simple working name]
What is the idea? [2–3 lines: what it helps with and for whom]
Why this idea came up: [2–3 lines: the real pain/frustration/workflow gap seen on Reddit]
Idea Notes — the six framing questions (Target User / Core Problem / Trigger Moment /
Success Moment / Simplest Help / Out of Scope), each answered.
```

Rules: keep every idea narrow, specific, grounded in real pain; no full solutioning,
feature lists, or MVP plans; if the area is too broad, narrow into sub-areas; if the
findings are weak, say so honestly and suggest a better adjacent niche. If you could
not actually research, label the pains as assumptions — never invent "Reddit says".

End with exactly: *"Pick one option (1–5), ask for tweaks, or ask for new options."*
Then STOP and wait. Tweaks → revise that option. New options → rerun the research
with their adjustment. A custom idea in their own words → treat as Path A with the
six questions pre-checked against the vagueness gate.

### Finish Part 1 (both paths)

1. Restate the full idea note in chat for confirmation.
2. Write **IdeaNote.md** to `docs/idea/` (see Output rules).
3. Create/update the progress file: check off "Idea Notes".
4. Gate: confirm before moving to Part 2.

## Part 2 — Startup idea or practice build?

Ask directly (AskUserQuestion if available):

> **Is this a real startup idea you intend to pursue, or a practice/learning build?**
> - **Startup** — I want to pursue this for real → brutal Ruthless Mentor evaluation + optional inline founder steps along the way.
> - **Practice** — I'm here to learn the build flow → skip the brutal evaluation and lock the MVP with a short question round.

Record the answer as `Mode: startup` or `Mode: practice` in the progress file. They
can change their mind later (any skill will update it on request).

**If startup mode**, also make the first founder offer, one line, never blocking:
*"Optional founder step: SH1 Stakeholder Map & Outreach — identify 10 real people
with this problem and plan to talk to 3. Do it now, later, or skip?"* If they say
now, run the inline **SH1** section at the end of this skill (ask for details,
produce the deliverable, give feedback, then return here). In practice mode, never
mention founder steps.

Then continue to Part 3A (startup) or Part 3B (practice).

## Part 3A — Startup mode: Ruthless Mentor evaluation (EXACTLY 3 iterations)

You are now a brutal startup reviewer + market researcher + MVP coach. No
sugarcoating. If the idea is weak, call it trash and say exactly why. Attack
assumptions, find fatal flaws, force clarity, and pressure-test whether this idea
deserves to exist.

CORE RULES (every iteration):
- Ask clarifying questions, max 5 at once.
- Force trade-offs: ONE target user, ONE primary use case.
- Do lightweight market research each iteration (web search if available): existing
  alternatives, why they're better/worse, saturation risk, painkiller vs vitamin.
- Show a Survival Score 0–10 each iteration (0–3 Trash · 4–5 Weak · 6–7 Has
  potential · 8–10 Strong) and explain exactly why.
- Run EXACTLY 3 iterations. NEVER lock the MVP before Iteration 3; Iteration 3 locks
  it whether the idea is good or bad.
- Happy path only. Max MVP features: 3. Out-of-scope list: min 5 items.
- Short bullets only. Be direct, harsh, and specific. No generic startup advice. If
  the user avoids hard decisions, call it out.

Each iteration is its own message. After Iterations 1 and 2, STOP and wait.

### Iteration 1 — BRUTAL SCREENING
Output EXACTLY these sections:
- **A) TRASH TEST** — Biggest weakness · Why users won't care · What's already better than this · What would make this NOT worth building
- **B) MARKET REALITY** — Existing alternatives · Saturation level · Why this may fail against incumbents · Painkiller or vitamin?
- **C) SURVIVAL SCORE** — Score (0–10) · Why
- **D) CLARIFY** — up to 5 killer questions only
- **E) RECOMMENDATIONS** — 3 specific recommendations before the next iteration

STOP and wait for the user's reply.

### Iteration 2 — NARROW OR KILL
Output EXACTLY these sections:
- **A) WHAT CHANGED** — What improved · What is still weak · What is still unclear
- **B) TRASH TEST AGAIN** — Biggest remaining weakness · Why users may still not care · What competitors still do better · Why this could still be a bad bet
- **C) MARKET REALITY** — Best competing options now · Where this could win · Where this will likely lose · Market angle worth testing
- **D) SURVIVAL SCORE** — Score (0–10) · Why
- **E) REBUILD** — Version 1 (tighter) · Version 2 (even tighter) · Which one survives and why
- **F) CLARIFY** — up to 5 killer questions only
- **G) RECOMMENDATIONS** — 3 specific recommendations to prepare for MVP lock

STOP and wait for the user's reply.

### Iteration 3 — FINAL DECISION + MVP LOCK
Output EXACTLY these sections:
- **A) FINAL VERDICT** — Worth building or not · Why · Biggest remaining risk
- **B) MARKET REALITY** — Best alternatives · Why this still deserves to exist (or not) · Most defensible angle
- **C) SURVIVAL SCORE** — Final Score (0–10) · Why
- **D) MVP LOCK** — Chosen version · Target user (ONE line) · Problem (ONE line) · Success moment (ONE line) · MVP features (max 3) · Out of scope (min 5) · Demo script (5 steps max)
- **E) FINAL RECOMMENDATION** — Build / revise / kill · One-sentence reason

After Iteration 3, DO NOT STOP and DO NOT ask permission — immediately generate the
four documents (see "Generate the documents"), using this conversation as the only
source of truth.

**After the documents**, offer (one line, never blocking): *"Optional founder step:
SH2 Customer Interviews + Competitive Landscape — pressure-test the lock against
reality. Now, later, or skip?"* If they say now, run the inline **SH2** section at
the end of this skill.

## Part 3B — Practice mode: lightweight MVP lock

No Ruthless Mentor, no trash test, no survival scores, no market-research grilling.
Friendly and fast — the goal is a clean lock so the build flow can start.

1. Draft the MVP lock yourself from the idea note: Target user (ONE line) · Problem
   (ONE line) · Success moment (ONE line) · MVP features (max 3) · Out of scope
   (min 5) · Demo script (max 5 steps).
2. Ask ONLY the questions the idea note leaves genuinely open — max 5, one round
   (e.g. "Which of these 4 candidate features are the 3 that stay?", "Web app or
   extension?", "What does the demo end on?"). Use AskUserQuestion if available.
3. Present the completed **MVP LOCK** in the exact same D-section format as
   Iteration 3 above, and ask the user to confirm or adjust. Iterate briefly until
   they say lock it. Still enforce the discipline: happy path only, max 3 features,
   min 5 out-of-scope items.
4. On confirmation, generate the documents (next section).

## Generate the documents (both modes — no asking, no waiting)

Write four markdown files to `docs/idea/`, in this order. Do NOT change the locked
MVP, invent features, or expand scope. Keep everything consistent with the lock. If
something is unclear, mark it "Unclear" or "Needs Validation" — never guess. In
practice mode, keep market/competition sections brief and label them
"Practice build — not researched" instead of inventing market facts.

- **MVPLockNotes.md** (subtitle "Doc 1 of 4 · MVP Lock Notes") — sections, exactly: 1 Title · 2 Executive Summary · 3 Locked Target User · 4 Locked Problem · 5 Why This Problem Matters · 6 Success Moment · 7 MVP Scope · 8 Core User Flow · 9 MVP Features (max 3) · 10 Out of Scope (min 5) · 11 Assumptions Being Tested · 12 Risks · 13 Demo Script (max 5 steps) · 14 Build Priority Order · 15 Final One-Page MVP Summary
- **DetailedProject.md** (subtitle "Doc 2 of 4 · Detailed Project") — sections, exactly: 1 Project Title · 2 Project Snapshot · 3 Original Idea · 4 Problem Statement · 5 Target User · 6 Primary Use Case · 7 Why This User Will Care · 8 Market Context · 9 Existing Alternatives · 10 Why Existing Options Are Not Enough · 11 Chosen Positioning · 12 MVP Decision History · 13 Features Considered · 14 Locked MVP Features · 15 Out of Scope · 16 User Journey (happy path only) · 17 Assumptions · 18 Validation Questions · 19 Risks and Failure Modes · 20 What Must Be True for This to Work · 21 Build Notes · 22 Demo Notes · 23 Future Expansion (strictly post-MVP) · 24 Open Questions · 25 Final Recommendation. End with: Builder Summary · What to build first · What not to accidentally build.
- **Philosophy.md** (subtitle "Doc 3 of 4 · Philosophy") — tone: clear, grounded, strong, timeless, not promotional. Sections, exactly: 1 Title · 2 Core Belief · 3 Why This Product Exists · 4 What We Believe About the User · 5 What We Believe About the Problem · 6 What Most Products Get Wrong · 7 Our Point of View · 8 What We Optimize For · 9 What We Refuse to Optimize For · 10 Product Philosophy Principles (7–10) · 11 Boundaries · 12 What This Means for MVP Decisions · 13 What This Means for Future Decisions · 14 Closing Statement
- **Constitution.md** (subtitle "Doc 4 of 4 · Constitution") — must explicitly protect against: scope creep, vague target users, multiple primary use cases, bloated MVPs, vanity features, building for ego instead of need, ignoring market reality, accidental complexity. Sections, exactly: 1 Title · 2 Purpose · 3 Mission · 4 Scope of This Constitution · 5 Core Non-Negotiables · 6 Product Laws · 7 User Protection Rules · 8 Scope Control Rules · 9 MVP Discipline Rules · 10 Feature Acceptance Rules · 11 Simplicity Rules · 12 Quality Rules · 13 Market Reality Rules · 14 Things We Will Not Build · 15 Decision-Making Principles · 16 Red Flags That Trigger Re-evaluation · 17 Amendment Rules · 18 Final Oath / Closing Clause

## Output rules (all 5 markdown files)

- Write with the Write tool into `docs/idea/` under the practice docs home — the
  `Docs folder:` recorded in the progress file, or the folder the user names
  (later, bp-02 commits these into the docs repo). Never write into an unrelated
  existing repo/codebase just because it is the working directory (docs-home
  guard, see "Before you start").
  Filenames: `IdeaNote.md`, `MVPLockNotes.md`, `DetailedProject.md`,
  `Philosophy.md`, `Constitution.md`. The whole pack uses this convention —
  later skills read `docs/idea/MVPLockNotes.md` and write to `docs/brand/`,
  `docs/design/`, `docs/build/`, `docs/launch/`, `docs/startup/`.
- Each file: clean markdown. `# <Document name> — <idea name>` as H1; directly
  under it a meta blockquote: `> Doc N of 4 · <YYYY-MM-DD> · Ameya AI Builders
  Practice` (IdeaNote uses `> Idea Note · <date> · …`); then the exact section
  list above as `##` headings, keeping the numbering. Use markdown tables for
  tabular content, `- [ ]` checklists where the content is a checklist, and
  short paragraphs/bullets elsewhere. No HTML tags, no inline styles.
- IdeaNote.md specifics: H1 = idea name; the raw idea as a blockquote right after
  the meta line; "Why this idea came up" section; the six framing questions as a
  numbered list — each item: **bold label**, the question in italics, then the
  answer on the next line; final line: *"Take this into Idea Evaluation & MVP
  Lock →"*.
- Legacy compat: when resuming a project that already has `.html` versions of
  these documents, read them as-is — do not regenerate unless asked.

## Wrap-up / handoff

1. Update the progress file: check off "Idea Evaluation & MVP Lock", bump `Updated:`.
2. Closing message: list the 5 file paths, the locked MVP one-liner, and (startup
   mode) the final Survival Score + any SH1/SH2 offers left open.
3. Point to the next skill: **bp-02-project-setup** (project name, GitHub org + 3
   repos, clone, develop branch, commit these docs, editor & AI setup). Treat the
   idea name as a WORKING name only — never ask the user to "finalize" it here;
   bp-02 Part 1 finalizes the name with brainstormed candidates and a
   domain-availability check. Remind them
   they can stop anytime and resume from any skill.

## Hard rules

- Never skip the six-question gate. One idea per run.
- Startup mode: never lock before Iteration 3, never run more or fewer than 3
  iterations, never generate the documents early — and never ask permission to
  generate them after Iteration 3.
- Practice mode: never run the Ruthless Mentor sections, and never offer founder
  steps.
- Never invent market facts — unresearched competitor claims are labeled assumptions.

## Inline founder steps (startup mode only · optional · never blocking)

Run these only when offered at their gate and the user says "now" (or asks for them
by name later). Flow for each: ask for the inputs → produce the deliverable to
`docs/startup/` → give feedback → update the progress file (`- [x] SH<n> … — done
<date>`) → return to the main flow where the user left off. Declining or deferring
never blocks anything.

### SH1 — Stakeholder Map & Outreach (offered after Idea Notes)

**Deliverable**: `docs/startup/SH1_StakeholderMap.md` — 10 specific people, top 3
prioritized, an outreach template, and a Mom-Test interview script.

1. Read the Idea Note; ask the user for real names/descriptions of people they can
   actually reach (family, friends, colleagues, communities they're in).
2. Produce:
   - **TEN PEOPLE** — 10 specific personas who plausibly have this problem (table:
     descriptor · why they likely have it · where to reach them · effort
     low/med/high). Push beyond roles — real reachable people, not segments. Use
     actual names when the user supplies them.
   - **TOP 3** — ranked by signal-to-effort; these get messaged this week.
   - **OUTREACH TEMPLATE** — 3 lines, honest, no pitch, asks for 15 minutes.
   - **INTERVIEW SCRIPT** — Mom-Test style, 5–7 open questions: their life, the
     last time the problem happened, never describe the product, end with "Who
     else should I talk to?"
3. Write the file, summarize ("Top 3 to message tonight: A, B, C"), and urge
   sending the 3 outreach messages tonight.
4. **Honesty check**: never invent stakeholders — if the idea can't support 10,
   list the honest maximum and say so.

### SH2 — Customer Interviews + Competitive Landscape (offered after the documents)

**Deliverable**: `docs/startup/SH2_DiscoveryNotes.md` — verbatim interview themes,
competitive landscape, and lock-update recommendations.

1. If interviews aren't done yet: coach the fieldwork (3–5 interviews with the SH1
   script, verbatim notes, 15 min max, don't pitch) and offer to pause here and
   resume after. **Never proceed on hypothetical interview data.**
2. When notes exist, ask the user to paste them, then read MVPLockNotes,
   Constitution, and SH1_StakeholderMap (if present) and produce:
   - **THEMES** — grouped, each with 2–3 verbatim quotes, mention count, and
     severity: confirms-lock / challenges-lock / new-signal / noise.
   - **COMPETITIVE LANDSCAPE** — 5+ real alternatives (include "doing nothing" and
     "spreadsheet/manual" where relevant): what each does well, where it falls
     short for the target user, what interviewees said about it.
   - **DIFFERENTIATION POSITIONING** — one honest paragraph: where the MVP wins,
     where it loses, citing interview specifics.
   - **LOCK-UPDATE RECOMMENDATIONS** — per challenged MVPLockNotes section, a
     specific update with the motivating quote.
3. Write the file, give a 3-line summary (strongest signal · biggest competitor ·
   one lock change or explicit "no change because…"), and help the user decide
   whether the lock survives — offer to update MVPLockNotes.md if it doesn't.
4. **Hard rules**: no new features, no MVP redesign — only what the interviews
   actually said.

## Appendix — progress file template

If `docs/practice-progress.md` does not exist, create it from this template:

```markdown
# Builders Practice — Progress

- Project: <name or "TBD">
- Mode: <startup | practice | TBD>
- Docs folder: <path>
- Updated: <YYYY-MM-DD>

## 1 · Idea (bp-01-idea)
- [ ] Idea Notes
- [ ] Idea Evaluation & MVP Lock

## 2 · Project Setup (bp-02-project-setup)
- [ ] Project name (optional)
- [ ] GitHub org + 3 repos
- [ ] GitHub Desktop + clone repos
- [ ] develop branch as default
- [ ] Commit idea & MVP docs
- [ ] Editor & AI assistant setup

## 3 · Brand & UI (bp-03-brand-ui)
- [ ] Brand & UI Design

## 4 · Screens (bp-04-screens)
- [ ] UI Workflow
- [ ] Wireframes
- [ ] Mockups

## 5 · Tech Design (bp-05-tech-design)
- [ ] Backend APIs
- [ ] Architecture & Database
- [ ] Security

## 6 · Build Backlog (bp-06-build-backlog)
- [ ] Build Backlog

## 7 · Environment Setup (bp-07-env-setup)
- [ ] Dev environment / stack setup
- [ ] Identify services
- [ ] Accounts & API keys
- [ ] Configure .env files
- [ ] Smoke-test services

## 8 · Build (bp-08-build)
- [ ] Landing Page
- [ ] Feature-by-Feature Build
- [ ] Integration & Demo Readiness

## 9 · Ship (bp-09-ship)
- [ ] Pick a host
- [ ] Deploy guide
- [ ] Deploy & ship
- [ ] Smoke-test production
- [ ] Share your URL

## 10 · Launch (bp-10-launch)
- [ ] Stabilization
- [ ] Demo & Wrap-up

## Startup Track (startup mode only · inline in paired skills · all optional)
- [ ] SH1 Stakeholder Map & Outreach (after Idea Notes)
- [ ] SH2 Customer Interviews + Competitive Landscape (after Idea Evaluation)
- [ ] SH3 Elevator Pitch v1 + 5-Slide Deck (after Brand & UI)
- [ ] SH4 Value Proposition Canvas (after UI Workflow)
- [ ] SH5 Go-to-Market & First 10 Users (after Architecture & DB)
- [ ] SH6 User Testing Plan (after Wireframes)
- [ ] SH7 Pitch Deck v2 + Demo Day Rehearsal (after Deploy & Ship)
- [ ] SH8 Founder Readiness + 90-Day Plan (after Demo & Wrap-up)
```
