# Advisors Plugin

Structured thinking partners — ideation, strategy, and curriculum design.

## Install

```bash
# During development
claude --plugin-dir ./plugins/advisors

# For persistent use
claude plugin install ./plugins/advisors --scope user
```

## Skills

### Ideate

Guide an idea from spark to evaluated concept. Structured development dialogue, automated market research, and honest scoring — outputs a polished markdown document.

```
/advisors:ideate
/advisors:ideate A CLI tool that helps developers manage database migrations
```

## Modes

The skill adapts based on intent. During capture, it asks whether the idea is:

| Mode | Intent | Focus |
|------|--------|-------|
| **Product** | Building for others | Full market analysis, competitive positioning, business viability |
| **Personal** | Solving your own problem | What exists, why it doesn't work, feasibility, ongoing costs |
| **Learning** | Building to learn | Learning goals, scope calibration, reference implementations |

## Phases

1. **Capture** — Establish the idea, one-line spark, mode, and output path
2. **Develop** — Deep structured dialogue (areas vary by mode)
3. **Research** — Automated investigation driven by the develop phase's research brief
4. **Evaluate** — Score against criteria appropriate to the mode
5. **Output** — Write a polished markdown document with frontmatter, evaluation, and next steps

## Develop Phase

The core of the skill. Claude acts as a rigorous thinking partner. Which areas are explored depends on the mode:

| Area | Product | Personal | Learning |
|------|---------|----------|----------|
| Problem Space | Full | Reframed | Skip |
| Learning Goals | Skip | Skip | Full |
| Audience & Scope | Full | Skip | Skip |
| Competitive Landscape | Full | Reframed | Reframed |
| Core Thesis & Positioning | Full | Simplified | Skip |
| Opportunity & Timing | Full | Skip | Skip |
| MVP / First Version | Full | Simplified | Simplified |
| Assumption Stress Test | Full | Simplified | Simplified |
| Gap Analysis & Research Brief | Full | Reframed | Reframed |

Principles:
- One question at a time, each building on the previous answer
- Proposes specific framings instead of open questions
- Challenges weak thinking and refuses vague answers
- Does not move on until each area is sharp
- Produces a concrete research brief for Phase 3

Note: Assumption Stress Test comes after MVP / First Version so it can capture assumptions from all preceding areas, not just the first few.

## Research Phase

Uses **WebSearch** for discovery and **WebFetch** for specific known URLs. Scope varies by mode:

- **Product** — Full competitive analysis, market signals, opportunity scanning, manual follow-up URLs (with actual search terms substituted)
- **Personal** — Verify existing tools, check for solutions the user missed, confirm the gap is real
- **Learning** — Find reference implementations, learning resources, community activity, difficulty signals

WebFetch sources include AlternativeTo, SaaSHub, Product Hunt, Trustpilot, Wikipedia, SubredditStats, npm trends, OSSInsight, Hacker News, and others.

Research is domain-aware — the tool selection adapts for mobile apps, developer tools, hardware, B2B enterprise, content/media, and services rather than defaulting to SaaS-focused sources.

## Evaluation

Criteria and verdicts are mode-specific:

**Product:**

| Criterion | Weight |
|-----------|--------|
| Impact | 0.25 |
| Feasibility | 0.20 |
| Effort | 0.20 |
| Market Fit | 0.20 |
| Novelty | 0.15 |

Verdicts: **Promising**, **Needs Work**, **Weak**

**Personal:**

| Criterion |
|-----------|
| Utility |
| Feasibility |
| Effort |
| Gap |

Verdicts: **Build it**, **Maybe**, **Skip it**

**Learning:**

| Criterion |
|-----------|
| Learning Value |
| Feasibility |
| Effort |
| Novelty |

Verdicts: **Go for it**, **Scope it down**, **Find a better project**

Effort is inverted in all modes (10 = very low effort). Non-optimal verdicts include a "What Would Change This" note identifying specific changes that could upgrade the verdict.

## Output

Each document includes:
- YAML frontmatter with date, mode, and verdict
- All relevant sections from the session, written in the user's voice
- Evaluation scores with rationale
- A **Next Steps** section with 2-3 concrete actions based on the verdict

## Session Resilience

Long sessions risk hitting context limits. The skill checkpoints progress to a scratch file after each phase. If a session is interrupted, invoking the skill again detects the scratch file and offers to resume. The scratch file is cleaned up when the final document is written.
