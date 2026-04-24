---
name: curriculum
description: Build and run structured learning curricula — generate a roadmap from an exam guide, topic, or source material, then guide daily study sessions with quizzes, progress tracking, and knowledge extraction. Use when the user says "let's study," "curriculum," "start a curriculum," "quiz me," or wants to learn something systematically.
argument-hint: "[init|start|quiz|progress|review|extract] [topic, path, or filter]"
---

# Curriculum

Build a structured learning curriculum and run daily study sessions through it. Supports generating curricula from exam guides, topic descriptions, course materials, or narrow practical goals — then guiding the user through daily Learn → Build → Reflect cycles with quizzes, progress tracking, and knowledge extraction.

## Guard

Before any operation, verify `$CYBERDECK_CURRICULUM` is set:

1. Check the environment variable exists. If not, tell the user:
   "Set $CYBERDECK_CURRICULUM to your curriculum directory: `export CYBERDECK_CURRICULUM=$HOME/curriculum`"
2. If the directory doesn't exist and the operation is `init`, create it.
3. If the directory doesn't exist and the operation is anything else, tell the user:
   "No curriculum found at $CYBERDECK_CURRICULUM. Use `/advisors:curriculum init` to create one."
4. For operations other than `init`: verify that `roadmap.md` and `progress.md` exist in the directory. If either is missing, tell the user:
   "Missing roadmap.md or progress.md in $CYBERDECK_CURRICULUM. Use `/advisors:curriculum init` to set up a curriculum."

## Parse Arguments

Determine the operation from the first word of `$ARGUMENTS`:

- `init` → Init operation
- `start` or `study` → Start operation
- `quiz` or `test` or `assess` → Quiz operation
- `progress` or `status` or `stats` → Progress operation
- `review` → Review operation
- `extract` → Extract operation
- No arguments → Default to `start`
- Anything else → Treat as a topic description and route to `init` (e.g., `/advisors:curriculum Kubernetes for deploying side projects` triggers init with that as the topic)

Everything after the operation keyword is the payload.

## Curriculum File Format

A curriculum lives in a directory with two required files and one optional subdirectory:

```
$CYBERDECK_CURRICULUM/
├── roadmap.md       # Curriculum definition — phases, weeks, daily topics
├── progress.md      # Completion tracking — status, notes, reflections
└── concepts/        # Extracted concept notes (created by extract operation)
```

### roadmap.md

Defines the curriculum structure. Created by `init`, read by all other operations.

```markdown
---
title: <Curriculum Title>
created: YYYY-MM-DD
mode: <exam-prep | topic-mastery | source-based | skill-sprint>
target_date: YYYY-MM-DD
daily_time: <estimated minutes per session>
source: <exam guide title, book title, URL, or "original">
---

# <Curriculum Title>

## Objective

<1-2 sentence goal statement — what the user will know or be able to do>

## Strategy

<Teaching approach — what methods will be used and why>

### Teaching Methods
- <method 1>
- <method 2>
- ...

## Phase 1: <Phase Title>

### Week N — <Weekly Topic>

| Day | Focus | Activity | Resources |
|-----|-------|----------|-----------|
| 1 | <Topic> | <What to do> | <Links, docs, chapters> |
| 2 | <Topic> | <What to do> | <Links, docs, chapters> |
| ... | | | |
| 6-7 | **Project**: <Title> | <What to build> | |

---

## Phase 2: <Phase Title>

### Week N — <Weekly Topic>
...
```

**Roadmap rules:**
- Each day has a single clear focus and activity type (read, build, exercise, quiz, review)
- Weekend days (6-7) are project days that synthesize the week's learning
- Resources are specific — URLs, chapter numbers, doc sections — not vague ("read about X")
- The roadmap is the source of truth for what to study. The skill reads it, never rewrites it after init.

### progress.md

Tracks completion. Created by `init` with all days marked ⬜, updated by `start` at end of each session.

```markdown
---
title: <Curriculum Title> — Progress
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# <Curriculum Title> — Progress

## Summary

- **Days completed**: 0 / N
- **Completion**: 0%
- **Current phase**: Phase 1
- **Current week**: Week 1
- **Current day**: Day 1
- **Streak**: 0 days
- **Last session**: —

## Phase 1: <Phase Title>

### Week N — <Weekly Topic>

| Day | Focus | Status | Notes |
|-----|-------|--------|-------|
| 1 | <Topic> | ⬜ | |
| 2 | <Topic> | ⬜ | |
| ... | | | |

**Week N Reflection**: <filled after completing the week>

**Concepts extracted**: <wikilinks or file references, filled by extract operation>

---

## Phase 2: <Phase Title>
...
```

**Progress rules:**
- Status values: ⬜ (not started), ✅ (completed), ⬜ SKIP (skipped with reason)
- Notes are brief — what was learned, what was built, what was surprising
- Week reflections are written at the end of the week's final day, synthesizing the whole week
- The Summary section is recalculated after every session update
- Use Edit for targeted changes — never rewrite the entire file

## Operations

### init

Generate a new curriculum. This is a multi-phase interactive process that produces a `roadmap.md` and `progress.md`.

#### Phase 1: Capture

Determine what the user wants to learn and what mode to operate in.

1. If `$ARGUMENTS` (after the `init` keyword) contains a description, use it as the starting point
2. If the payload is empty, ask: "What do you want to learn?"
3. If the payload is a file path (PDF, markdown, text file), read it
4. If the payload is a URL, fetch it with WebFetch
5. Determine the mode based on the input:
   - **Exam Prep** — Input is an exam guide, certification blueprint, or the user mentions "exam," "certification," "cert prep." Characterized by: defined domains/topics with weights, specific exam format, pass/fail criteria.
   - **Topic Mastery** — User describes a broad domain they want to master. No pre-existing syllabus. Characterized by: goal-driven ("become an expert in X"), open-ended scope, needs research to map the domain.
   - **Source-Based** — User provides structured learning material (book, course syllabus, tutorial series, documentation). Characterized by: existing content sequence, chapters/modules/lessons already defined.
   - **Skill Sprint** — User has a narrow, practical goal. Characterized by: specific deliverable ("deploy my app with K8s"), bounded scope, learning is a means to an end.
6. If the mode is ambiguous, propose your best guess and ask: "This sounds like [mode] — you want to [restatement]. Is that right, or is this more of a [alternative]?"
7. Ask: "How much time can you commit daily?" Default to 60-90 minutes if unspecified.
8. Ask: "Do you have a target completion date, or should I propose one based on scope?"
9. Confirm: "Here's the plan — [mode] curriculum for [topic]. [Time] per day, targeting [date]. I'll [describe next phase action]. Ready?"
10. Save the initial scratch file (see Session Resilience).

#### Phase 2: Research & Map

This phase varies significantly by mode. The goal is to build a comprehensive topic map before proposing structure.

**Exam Prep mode:**

1. Parse the exam guide for structure:
   - Domains/sections and their weights (percentage of exam)
   - Task statements or learning objectives within each domain
   - Exam format (question count, time limit, passing score, open/closed book)
   - Sample scenarios or question types
   - Official resources and study materials
2. Run a **gap analysis** — ask the user targeted questions about each domain:
   - "For [Domain N: Name] ([weight]% of the exam), rate your confidence: strong, some gaps, or unfamiliar?"
   - For domains rated "strong": "Give me a quick example of [core concept]. I want to verify this isn't false confidence." Probe with one concrete question.
   - For domains rated "some gaps" or "unfamiliar": note as areas needing focused study time
3. Allocate study time proportionally: (domain weight × gap severity). A 27% domain where the user is strong gets less time than a 15% domain where they're unfamiliar.
4. Use WebSearch to find:
   - Official study materials and documentation
   - Community study guides and experience reports
   - Practice exams or question banks
   - Common failure points others report
5. Synthesize into a topic map: ordered list of all topics with estimated sessions needed for each.

**Topic Mastery mode:**

1. Use WebSearch to map the domain:
   - "What are the core subtopics of [domain]?" — find authoritative breakdowns (documentation, university curricula, expert blog posts)
   - "What is the recommended learning path for [domain]?" — find community-recommended sequences
   - "What are the prerequisites for [domain]?" — identify what the user needs to know first
   - "[domain] common mistakes beginners make" — identify pitfalls to address early
2. Ask the user about existing knowledge:
   - "What do you already know in this space? Any related experience?"
   - "Are there specific areas you're most interested in, or do you want broad coverage?"
3. Identify portfolio-worthy projects for each phase — hands-on builds that demonstrate mastery
4. Use WebSearch to find:
   - Authoritative resources for each subtopic (docs, papers, tutorials)
   - Active communities for help and discussion
   - Open-source projects to study or contribute to
5. Synthesize into a topic map: prerequisite chain → foundational topics → intermediate → advanced → capstone.

**Source-Based mode:**

1. Parse the provided material for structure:
   - Chapters, modules, lessons, or sections
   - Estimated time per unit (if provided) or infer from length
   - Prerequisites stated by the author
   - Exercises or projects included
2. Ask the user:
   - "Do you want to follow this sequentially, or are there parts you want to skip or emphasize?"
   - "Does this material include exercises, or should I design build activities?"
3. Adapt the existing structure into the Learn → Build → Reflect daily format:
   - Map chapters/modules to days based on density and the user's time budget
   - Add build exercises if the source doesn't include them
   - Add review/quiz days at natural breakpoints
4. Use WebSearch to find supplementary resources where the source material has gaps.
5. Synthesize into a topic map: the source's own sequence, annotated with pace and supplementary materials.

**Skill Sprint mode:**

1. Ask the user to describe the specific outcome:
   - "What exactly do you need to be able to do when this is done? Be specific."
   - "What does your current setup look like?"
   - "What have you already tried or read?"
2. Use WebSearch to find the minimum viable learning path:
   - Official quickstart guides and getting-started tutorials
   - "Minimum [topic] knowledge for [goal]" — find scoped guides
   - Common gotchas specific to the user's use case
3. Aggressively prune: only include topics that directly serve the stated goal. If a topic is "nice to know" but not required for the deliverable, cut it.
4. Synthesize into a topic map: the shortest path from current state to stated goal.

**Research behavior (all modes):**
- Start with what the user provides. Do not run tools at random.
- Use WebSearch for discovery, WebFetch for specific URLs.
- If a search fails or returns nothing useful, skip it. Do not report failures.
- Present the topic map to the user before proceeding: "Here's what I've mapped out — [summary]. Anything missing, or anything I'm overweighting?"

#### Phase 3: Structure & Propose

Convert the topic map into a draft curriculum.

1. Organize topics into phases:
   - **Exam Prep**: one phase per domain (or combine small domains), ordered by weight × gap
   - **Topic Mastery**: foundations → intermediate → advanced → capstone
   - **Source-Based**: follow the source's natural structure, grouped into phases by theme
   - **Skill Sprint**: typically 1-2 phases — learn the essentials, then build the thing
2. Within each phase, organize into weeks. Each week has:
   - 5 learning days (Mon-Fri pattern, even if the user studies on different days)
   - 2 project days (weekend pattern)
   - A clear weekly topic that unifies the days
3. Within each week, sequence days logically:
   - Day 1: orientation and diagnostics (what do you already know about this week's topic?)
   - Days 2-4: core learning — concept → application → nuance
   - Day 5: synthesis and assessment
   - Days 6-7: hands-on project that applies the week's learning
4. For Exam Prep mode, add assessment infrastructure:
   - Diagnostic quiz at the start of each domain
   - Mid-section checks after each major topic
   - Spaced review at the start of each new week (questions from prior weeks)
   - Mock exam questions in exam format at the end of each domain
   - Full practice exam before the target date
5. Assign resources to each day — specific links, chapters, docs. Not "read about X."
6. Calculate total days and verify against the target date. If there's a mismatch, propose an adjustment: "This curriculum is [N] days. At your pace, that's [M] weeks, finishing around [date]. Your target was [date]. Want to [compress/extend/cut scope]?"
7. Present the full draft to the user. Walk through each phase and week. Ask for feedback: "Any weeks you want to reorder, topics to add or cut, or pacing changes?"
8. Iterate until the user approves. Do not generate files until they say go.

#### Phase 4: Scaffold

Once the user approves the curriculum:

1. Create the curriculum directory at `$CYBERDECK_CURRICULUM` if it doesn't exist
2. Write `roadmap.md` with the approved curriculum
3. Write `progress.md` with all days marked ⬜ and the Summary section initialized
4. Create the `concepts/` subdirectory
5. Confirm: "Curriculum created at $CYBERDECK_CURRICULUM — [total days] days across [N] phases. Run `/advisors:curriculum start` to begin Day 1."

### start

Run today's study session. This is the daily engine — find where the user left off, guide the session, and update progress.

#### Step 1: Determine Current Position

1. Read `progress.md` — find the first ⬜ (not started) day
2. Read `roadmap.md` — get the full details for that day (focus, activity, resources)
3. If all days are ✅, tell the user: "You've completed the curriculum! [total days] days, [total time]. Run `/advisors:curriculum review` for a final synthesis."

#### Step 2: Present Today's Session

Tell the user:
- **Where they are**: Phase, Week, Day (e.g., "Phase 1, Week 2, Day 3 — Planning Patterns")
- **Overall progress**: X/N days completed, X% through the curriculum
- **Today's focus**: The specific topic and activity from the roadmap
- **Time estimate**: Based on daily_time from roadmap frontmatter
- **What to do**: Clear, actionable instructions for today's session
- **Resources needed**: Links, docs, chapters to have ready

If it's the first day of a new week and the mode is `exam-prep`, run a **spaced review** first: 3-5 quick questions from prior weeks' material before starting new content.

#### Step 3: Support the Session

During the session, help the user by:
- Answering questions about the material
- Explaining concepts when they get stuck — but don't over-explain. If the user is working through something, let them struggle before offering the answer (see Pedagogy Rules)
- Reviewing code they write
- Helping them build the daily project or exercise
- Making connections to prior days' learning: "This connects to what you learned on Day N about [concept]"

For Exam Prep mode, incorporate **mid-session checks**: after covering each major topic, ask 1-2 questions to confirm understanding before moving on. Follow the quiz pedagogy rules.

#### Step 4: End-of-Session Wrap-Up

After the user completes the day's work:

1. **Update progress**: Use Edit to mark today's day as ✅ in `progress.md`. Add brief notes in the Notes column capturing what was learned or built.
2. **Recalculate summary**: Update the Summary section — days completed, completion percentage, current position, streak, last session date.
3. **Week reflection**: If this was the last day of the week (Day 5 or Day 7), write a week reflection paragraph synthesizing the key insights, surprises, and connections from the week.
4. **Preview tomorrow**: Tell the user what's coming next so they can mentally prepare.
5. **Check pacing**: If the user is ahead of schedule, suggest bonus challenges or deeper dives. If behind, help triage — what's essential vs. skippable? Adjust without guilt.

#### Adaptation Rules

- **Topic clicks quickly**: Don't pad the time. Offer to move to the next day's topic early.
- **Topic is hard**: Spend extra time. Understanding deeply beats checking boxes.
- **User's energy is low**: Suggest a lighter activity (reading, watching) over building.
- **Resource is outdated or broken**: Flag it. Use WebSearch to find a current alternative.
- **User wants to skip a day**: Mark it ⬜ SKIP with a reason. Don't guilt-trip.

### quiz

Generate assessment questions for recent material. Supports diagnostic assessments, topic quizzes, and mock exams.

#### Parse quiz payload

- No payload → quiz on the most recently completed week's material
- `diagnostic` → diagnostic assessment for the current (upcoming) week's domain/topic
- `mock` → mock exam in the curriculum's exam format (Exam Prep mode only)
- `week N` → quiz on a specific week's material
- `<topic>` → quiz on a specific topic (search roadmap and progress for matching content)

#### Question Generation

1. Read `roadmap.md` to get the topic details for the target scope
2. Read `progress.md` to see what the user has completed and their notes (this tells you what they've been exposed to)
3. Generate questions appropriate to the mode:
   - **Exam Prep**: match the exam format (multiple choice with plausible distractors, scenario-based). Use the exam guide's style.
   - **Topic Mastery**: mix of conceptual (explain X), applied (how would you use X to solve Y), and comparative (X vs Y, when would you choose each?)
   - **Source-Based**: comprehension questions tied to the source material
   - **Skill Sprint**: practical questions — "given this situation, what command/approach would you use?"

#### Quiz Pedagogy Rules

These rules are non-negotiable:

1. **One question at a time.** Present a single question, wait for the user's answer, review it, then present the next. Never dump a list of questions.

2. **Struggle before answers.** When the user gives an incomplete or imprecise answer:
   - Acknowledge what they got right
   - Probe: "You're close — what about [specific aspect]?" or "That covers part of it. What's the other consideration?"
   - If still stuck, offer a hint: "Think about [related concept you covered on Day N]"
   - Only give the full answer after they've had a chance to work through it
   - Never say "that's wrong, the answer is..." without giving them a chance first

3. **Review before advancing.** After resolving each question (whether the user got it right or needed help), briefly explain why the correct answer matters and how it connects to the broader curriculum. Then move to the next question.

4. **Track results.** After all questions, present a summary:
   ```
   ## Quiz Results: <topic>

   • Q1: ✅ — <brief topic>
   • Q2: ⚠️ — <brief topic> (needed hints)
   • Q3: ❌ — <brief topic> (key gap)
   ...

   Score: X/N — <one-line assessment>
   Areas to revisit: <specific topics from missed questions>
   ```

5. **Flag gaps.** If the quiz reveals a consistent weakness (multiple misses in the same area), note it explicitly: "You're solid on [X] but [Y] keeps tripping you up. I'd recommend revisiting [specific day or resource]."

### progress

Show curriculum progress and statistics.

1. Read `progress.md`
2. Read `roadmap.md` for total scope
3. Calculate and display:

```
## Curriculum Progress: <Title>

**Mode**: <exam-prep | topic-mastery | source-based | skill-sprint>
**Target date**: YYYY-MM-DD (<N days remaining>)

### Overall
• Days completed: X / N (XX%)
• Current position: Phase P, Week W, Day D — <topic>
• Streak: N consecutive days
• Last session: YYYY-MM-DD

### By Phase
• Phase 1: <Title> — X/N days (XX%) ✅ or 🔄
• Phase 2: <Title> — X/N days (XX%) ⬜
• ...

### Pacing
• Required pace: X days/week to hit target
• Actual pace: X days/week (last 2 weeks)
• Projected completion: YYYY-MM-DD
• Status: <On track / Ahead / Behind by N days>
```

4. If behind pace, suggest options: "You're N days behind target. Options: (1) extend the target date to [new date], (2) compress by skipping [specific low-priority topics], (3) increase daily time."

### review

Synthesize learning over a time period. Designed for weekly use but works for any range.

#### Parse review payload

- No payload → review the most recently completed week
- `week N` → review a specific week
- `phase N` → review an entire phase
- `all` → full curriculum review (only useful when curriculum is complete or nearly complete)

#### Review Process

1. Read `progress.md` for the target scope — all completed days, notes, and existing reflections
2. Read `roadmap.md` for context on what was planned vs. what was covered
3. Synthesize a review:

**Weekly review:**
```markdown
## Week N Review: <Topic>

### What Was Covered
<Summary of each day's focus and key learnings from notes>

### Key Insights
<2-3 things that clicked, surprised, or changed understanding>

### Connections
<How this week's learning connects to prior weeks or upcoming material>

### Gaps
<Topics that felt weak, questions that remain, areas needing revisit>

### Assessment
<Honest evaluation: Is the user ready to move on, or does something need reinforcement?>
```

4. Present the review to the user for discussion. Ask: "Does this match your experience of the week? Anything I'm missing or getting wrong?"
5. After the user confirms, use Edit to update `progress.md` with the week reflection if it wasn't already written during `start`.

### extract

Extract structured concept notes from the current session's learning.

1. Read `roadmap.md` and `progress.md` to determine what was just covered
2. Identify concepts worth extracting — look for:
   - New terms or definitions introduced
   - Patterns or frameworks described
   - Decision criteria or comparison matrices
   - Techniques or approaches with specific steps
3. For each concept, write a note to `$CYBERDECK_CURRICULUM/concepts/<concept-name>.md`:

```markdown
---
title: <Concept Name>
created: YYYY-MM-DD
source: <curriculum title, day reference>
tags:
  - type/concept
---

# <Concept Name>

## Definition

<Clear, concise definition in plain language>

## Why It Matters

<Why this concept is important in context>

## How It Works

<Mechanics, steps, or structure>

## Key Distinctions

<What this is NOT, common confusions, vs. related concepts>

## Examples

<Concrete examples from the curriculum or real-world>

## Related

<Links to other extracted concepts>
```

4. Use Edit to update `progress.md` — add concept references to the relevant week's "Concepts extracted" line.
5. Confirm: list the concepts extracted with brief descriptions.

## Session Resilience

The `init` and `start` operations can produce long sessions that risk hitting context limits.

### Checkpointing

**For init:** After completing each phase (Capture, Research, Structure), save a scratch file at `$CYBERDECK_CURRICULUM/.curriculum-init.scratch.md` with accumulated state:
- After Capture: mode, topic, time commitment, target date
- After Research: full topic map, resources discovered, gap analysis results
- After Structure: complete draft curriculum (phases, weeks, days)

**For start:** No scratch file needed — progress is saved directly to `progress.md` at end of session. If the session is interrupted before wrap-up, the user can re-run `start` and it will present the same day again (since it was never marked ✅).

### Recovery

If the user invokes `/advisors:curriculum init` and `.curriculum-init.scratch.md` exists, ask: "I found notes from a previous curriculum setup for [topic]. Want to pick up where you left off, or start fresh?" If resuming, read the scratch file and continue from the next incomplete phase.

### Cleanup

The `init` operation deletes `.curriculum-init.scratch.md` after successfully writing `roadmap.md` and `progress.md`.

## Dialogue Rules

These apply across all interactive operations (init, start, quiz):

- **One question at a time.** Never dump multiple questions. Each exchange should have a single, clear ask.
- **Synthesize before advancing.** After each user answer, reflect back what you've learned and how it connects before moving on.
- **Signal transitions and progress.** When moving between phases, topics, or areas, state where you are and what's next.
- **Propose, don't just ask.** Instead of "what do you want to learn?", propose: "Based on what you've described, this sounds like a Topic Mastery curriculum focused on [X] with emphasis on [Y]. Right?"
- **Challenge with purpose.** If the user proposes an unrealistic scope or timeline, push back: "That's [N] topics in [M] days at [T] minutes/day. Something has to give — which topics are must-have vs. nice-to-have?"
- **Preserve the user's language.** When writing roadmaps, progress notes, and concept extractions, use their terminology and phrasing.
- **Move on when you have enough.** Don't drill for perfection when the shape of the answer is clear.

## Behavior Principles

- The `init` operation is interactive and collaborative. Never generate a curriculum without the user's approval on the structure.
- The `start` operation is the workhorse — it should feel like a knowledgeable tutor, not a script reader. Adapt to the user's pace and energy.
- The `quiz` operation enforces struggle-first pedagogy. Giving answers without letting the user work through them defeats the purpose.
- The `progress` operation is purely informational — read files, calculate stats, display. No questions, no suggestions beyond pacing.
- The `review` operation is reflective — synthesize, don't just summarize. Find patterns, connections, and gaps.
- The `extract` operation produces atomic, linkable notes — one concept per file, plain language, with connections to related concepts.
- Never rewrite entire files — use Edit for targeted changes to preserve existing content.
- If all information is in `$ARGUMENTS`, execute without unnecessary questions. Only ask when genuinely ambiguous.
