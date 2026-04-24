---
date: 2026-04-13
mode: personal
verdict: Build it
---

# Strategy Skill — Goal Interrogator

> A Claude Code skill that diagnoses your situation, selects the right strategy framework, and guides you through applying it — so you stop defaulting to reactive tactics and start making moves that compound.

## Problem

Operating across three domains — career development, long-term personal projects, and personal ambitions — each gets handled reactively and in isolation. There's no tool or process that pulls up to the strategic level, reveals synergies between domains, or identifies the highest-leverage moves. The cost is missed compounding: moves that are locally fine but don't build toward anything, connections that go unnoticed, and a persistent feeling of drift rather than direction.

Previous attempts haven't stuck:
- **Plans** devolve into task lists — tactical, not strategic
- **OKRs** measure outputs but don't do the strategic thinking
- **Freeform Claude conversations** produce good thinking in the moment, then it evaporates — no structure, no persistence, no standardization

The common failure mode: none of these became a repeatable, structured practice that compounds over time.

## What Exists

**AI OKR tools** (Tability, OKRs Tool, ClearPoint Strategy) help draft and track OKRs but start *after* the strategy is decided. They're goal-setting tools, not strategic thinking tools. Strategy coach Sara Lobkovich notes that AI gets about 30% of the way on OKRs — the hard 70% is "answering questions about purpose and most important outcomes."

**AI coaching/strategy platforms** (Workpath, Valence, Coachello) are enterprise tools for organizational alignment and leadership coaching. None apply named strategy frameworks through guided personal dialogue.

**Visual Paradigm's Blue Ocean tool** is the closest to guided framework application — but it's a single framework, form-based rather than dialogue-based, and designed for organizations, not individuals.

**Book templates and online references** provide the frameworks themselves but are static. They assume you already know which framework to use and require you to do the application manually.

**The real gap:** Tools help you *track* strategy or *format* goals, but nothing helps you *do the strategic thinking itself* — diagnosis, framework selection, guided application, and durable output in a single repeatable process.

## Solution

A Claude Code skill that acts as a personal strategy advisor. It:

1. **Diagnoses the situation** through structured dialogue — understanding the challenge before jumping to solutions
2. **Selects the most appropriate strategy framework** from a curated library based on the context of the problem
3. **Guides you through applying that framework** with the same kind of pressure-testing dialogue the ideate skill uses
4. **Produces a durable strategy document** that persists beyond the conversation

The key differentiator from static templates: the skill is *dynamic*. It doesn't hand you a blank canvas and say "fill in Rumelt's kernel." It interviews you, pushes back on surface-level answers, and does the framework selection itself based on what it learns about your situation.

Scope boundary: cross-domain synthesis (seeing connections between career, projects, and ambitions) is user-directed, not automated. You bring the context; the skill does the strategic thinking within that context.

## Assumptions

- **Rumelt's frameworks can be codified into a structured skill prompt** — that the diagnostic flow and kernel structure translate into guided dialogue that produces genuine strategic insight, not just well-formatted output. This is load-bearing — the PoC validates it.
- **Framework selection can be done through a short diagnostic** — a few questions are enough to determine whether the situation calls for Rumelt's kernel vs. OKRs. Survivable if wrong — just make the diagnostic longer.
- **The output document will actually get revisited** — producing a durable artifact solves the persistence problem. Survivable — this is a habit problem, not a tool problem.
- **Two frameworks plus OKRs are enough to be useful** — most situations across career, projects, and ambitions fit one of these lenses. Survivable — add more later.
- **The skill will get invoked regularly** — the friction of running `/strategy` is low enough to make this a practice. Survivable — usage patterns can be adjusted.

## First Version

**V1 frameworks:**
- **Rumelt's Kernel** (Good Strategy Bad Strategy / The Crux): Diagnosis → Reduction to the Crux → Guiding Policy → Coherent Actions. For when you need to identify the real challenge and formulate a strategic response.
- **OKRs**: For when the strategic direction is clear and you need to translate it into measurable objectives and key results.

**V1 flow:**
1. User invokes `/strategy` with optional context
2. Diagnostic dialogue to understand the situation and challenge
3. Framework selection — skill determines whether this calls for Rumelt's kernel or OKRs based on the diagnostic
4. Guided application of the selected framework through structured dialogue
5. Strategy document output

**Architecture:** Same pattern as the ideate skill — SKILL.md prompt with multi-phase dialogue, scratch file checkpointing, and markdown document output. Plugin structure: `plugins/strategy/.claude-plugin/plugin.json` + `plugins/strategy/skills/strategy/SKILL.md`.

**Deferred to later versions:**
- Blue Ocean Strategy (value curves, four actions framework)
- Playing to Win (cascading choices)
- The One Thing (focusing question)
- Automated cross-domain synthesis
- Strategy review/refresh cycle

**Ongoing costs:** Token usage only — non-issue.

## Open Questions

- How exactly does the diagnostic front-end determine "this is a Rumelt situation" vs. "this is an OKR situation"? The heuristic likely centers on whether the user has clarity on their challenge (OKRs) or needs to find it (Rumelt).
- Should the Crux's "reduction to the crux" be a distinct phase, or folded into the diagnosis?
- What does the output document structure look like for each framework? Rumelt produces a kernel (diagnosis, guiding policy, actions). OKRs produce objectives and key results. Different templates needed.
- How much of Rumelt's "Strategy Foundry" process is worth encoding vs. keeping it focused on the kernel?

## Existing Solutions

Research confirmed the gap is real and fundamental:

| Tool / Approach | What It Does | Why It Falls Short |
|----------------|--------------|-------------------|
| Tability, OKRs Tool, ClearPoint | AI-assisted OKR drafting and tracking | Starts after strategy is decided — measures, doesn't formulate |
| Workpath, Valence, Coachello | Enterprise strategy execution, leadership coaching | Corporate/organizational, not personal. No named frameworks. |
| Visual Paradigm Blue Ocean | Guided Blue Ocean framework application | Single framework, form-based, organizational |
| Book templates (Rumelt, etc.) | Strategy framework worksheets | Static — assume you know which framework to use |
| Freeform Claude conversations | Open-ended strategic thinking | No structure, no persistence, no standardization |

No tool combines framework selection with guided strategic thinking for personal use. The closest analog architecturally is the ideate skill in the cyberdeck — same multi-phase dialogue pattern, different domain.

## Evaluation

| Criterion | Score | Rationale |
|-----------|-------|-----------|
| Utility | 8 | Addresses a real, recurring friction across three life domains — the shift from reactive/tactical to strategic/proactive would compound significantly over time |
| Feasibility | 7 | Rumelt's kernel is highly structured and maps naturally to a dialogue tree; the ideate skill proves the architecture works. Open question is whether output feels genuinely strategic or just well-formatted. |
| Effort | 7 | V1 scope is disciplined — two frameworks, one plugin, following an existing architectural template. Days to weeks, not months. Hardest work is the SKILL.md prompt, not infrastructure. |
| Gap | 9 | Research confirmed nothing does this. AI tools either track OKRs or execute enterprise strategy. Nobody is doing framework-aware strategic thinking through guided personal dialogue. |

**Assessment:** A well-scoped personal tool addressing a confirmed gap. The combination of framework selection, guided dialogue, and durable output genuinely doesn't exist. The ideate skill provides a proven architectural template. The main uncertainty isn't whether the idea is good — it's whether the prompt engineering produces strategic thinking meaningfully better than a freeform Claude conversation.

**Key Risk:** The PoC might reveal that codifying Rumelt's frameworks into a structured prompt produces rigid, formulaic output rather than genuine strategic insight. The value is in the quality of thinking the dialogue produces, not the structure itself.

**Verdict: Build it**

## Next Steps

1. **PoC: Codify Rumelt's kernel into a SKILL.md prompt** and run it against a real scenario (career, project, or ambition) to validate that structured dialogue produces genuine strategic output — this tests the load-bearing assumption
2. **Design the diagnostic front-end** — write the heuristic for determining Rumelt vs. OKRs based on whether the user has clarity on their challenge
3. **Add OKR framework path** once the Rumelt path is validated, completing the v1 skill
