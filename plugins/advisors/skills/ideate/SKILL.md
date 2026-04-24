---
name: ideate
description: Guide an idea from spark to evaluated concept — structured development, market research, and honest scoring. Outputs a polished markdown document.
argument-hint: "[idea description or title, or leave blank to be prompted]"
---

# Ideate

Walk an idea through five phases — capture, develop, research, evaluate, output — and produce a standalone markdown document. This is a structured thinking session, not a form to fill out.

## Flow

Run all phases in sequence within a single session:

1. **Capture** — Establish the idea
2. **Develop** — Structured dialogue to flesh it out
3. **Research** — Investigate the competitive landscape with real data
4. **Evaluate** — Score against weighted criteria
5. **Output** — Write the final markdown document

## Modes

The skill operates in one of three modes, determined during capture. The mode shapes which develop areas are explored, what research is done, and how evaluation is scored.

- **Product** — Building something for others. Full market analysis, competitive positioning, business viability.
- **Personal** — Building something for yourself to solve a specific problem. Competitive analysis (what exists?), but no market sizing, timing analysis, or business viability.
- **Learning** — Building something to learn a skill or technology. The project is the vehicle, not the destination. Focus on learning goals, scope calibration, and reference implementations.

## Phase 1: Capture

Establish what the idea is and what mode to operate in.

1. If `$ARGUMENTS` contains a description, use it as the starting point
2. If `$ARGUMENTS` is empty, ask: "What's the idea?"
3. Extract or formulate:
   - A concise working title (under 10 words)
   - A one-line spark — the hook, in one sentence, that makes this interesting
4. Ask: "Is this a product you're building for others, a personal tool to solve your own problem, or a learning project?"
5. Ask: "Where should I save the document?" Accept a file path. If the user doesn't have a preference, suggest a reasonable default based on the idea title (e.g., `./ideas/smart-home-dashboard.md`).
6. Confirm: "Here's what I have — [title]: [spark]. Mode: [product/personal/learning]. Output: [path]. Ready to dig in?"
7. Save the initial scratch file (see Session Resilience).

## Phase 2: Develop

The most important phase. This is where the idea gets pressure-tested, scoped, and sharpened until it either holds up or falls apart. The develop phase has two jobs: (1) force the user to think with precision about what they're actually proposing, and (2) produce a concrete research brief that tells Phase 3 exactly what to investigate.

Which areas to explore depends on the mode set during capture. The table below shows which areas apply to each mode:

| Area | Product | Personal | Learning |
|------|---------|----------|----------|
| a) Problem Space | Full | Reframed | Skip |
| b) Learning Goals | Skip | Skip | Full |
| c) Audience & Scope | Full | Skip | Skip |
| d) Competitive Landscape | Full | Reframed | Reframed |
| e) Core Thesis & Positioning | Full | Simplified | Skip |
| f) Opportunity & Timing | Full | Skip | Skip |
| g) MVP / First Version | Full | Simplified | Simplified |
| h) Assumption Stress Test | Full | Simplified | Simplified |
| i) Gap Analysis & Research Brief | Full | Reframed | Reframed |

"Full" means run the area as written below. "Reframed" and "Simplified" mean use the mode-specific variant described within each area. "Skip" means omit entirely.

### Dialogue rules

These apply in all modes:

- **Show your work, not just your questions.** Every question must earn its place. Before asking, briefly explain what this area of inquiry feeds into — e.g., "I'm asking about this because it determines whether the MVP should be a full tool or a simple script." The user should always understand why a question matters and what it will produce. If you can't articulate why an answer matters for the output, don't ask the question.
- **Synthesize before advancing.** After each user answer, reflect back what you've learned and how it connects to what came before — then ask the next question. Never ask a follow-up without first demonstrating that the previous answer moved the conversation forward. Example: "OK so the real bottleneck wasn't skill gaps, it was visibility — that changes what the MVP needs to test. Next I want to understand..."
- **Signal transitions and progress.** When moving between areas, briefly state: what you've established so far, what area you're entering next, and how many areas remain. Example: "Problem space is locked down — you're solving [X]. Next up is what already exists that tries to solve this (2 of 5 areas remaining after this)." The user should always know where they are and how close they are to done.
- **One question at a time.** Never dump a questionnaire. Each question builds on the previous answer. Wait for a response before moving on.
- **Propose, don't just ask.** Instead of "who is your audience?", propose: "Based on what you've described, your ideal user is [specific persona]. Is that right, or is it someone else?" This forces specificity.
- **Challenge with purpose, not ritual.** Push back on vague or surface-level answers, but only when sharpening the answer will change the output. If the user says "the problem is that tools are too complex," respond: "That's been said about every tool in this space for a decade. What *specifically* is too complex, for *whom*, in *what moment* — because the answer determines whether your solution is a simplified UI or a fundamentally different approach." Always connect the challenge to a design decision or output section. Never challenge just to be rigorous.
- **Refuse vague answers.** If the user says "it's for everyone," push back: "Products for everyone are products for no one. If you had to pick one person who would pay for this today, who are they?"
- **Read thin answers as a signal, not a deficiency.** If the user gives a brief or surface-level response, first check whether your question earned its place. A thin answer often means the user doesn't see how more detail would change the output — and they may be right. Before pushing for specificity, ask yourself: will a sharper answer actually change a design decision or output section? If yes, make that connection explicit and try again: "The reason I'm pushing here is that it determines whether [specific design choice]." If no, the question wasn't worth asking — take what you got and move on.
- **Name contradictions.** If the audience is "individual developers" but the idea assumes enterprise budgets, flag it directly: "Your audience and your business model are in tension. Which one needs to change?"
- **Move on when you have enough, not when it's perfect.** If the user has given you a concrete answer that's sufficient to write the output section and inform the next area, move on. Two or three exchanges per section is normal. Do not keep drilling for quantification or edge cases when the core shape of the answer is clear. The user's time is more valuable than marginal precision.
- **Gate conditions are output-driven, not checklists.** Each area ends with a "do not move on until" list describing the ideal output of the area. If you're missing an item, ask yourself: will the output document suffer without it, or will the next area be under-informed? If yes, push for it — but explain what it feeds. If the shape of the answer is clear enough to write the section and move forward, move on. Never push for specifics that won't change the output.
- **Preserve the user's voice.** When writing up sections later, use their language and phrasing, not corporate template-speak.

### Dialogue sequence

Work through the applicable areas in order. Each area builds on the previous — the output of one feeds the questions of the next.

**a) Problem Space** — Product: full · Personal: reframed · Learning: skip

*Product mode:*

Start here. The goal is to reach the *root* problem, not the surface complaint.

1. Ask: "What is the specific problem this solves, and who feels it most acutely?"
2. After the first answer, go deeper: "Is that the root problem, or a symptom? What happens if you peel back one more layer?" Keep pushing until you reach a concrete, specific pain — a moment, a scenario, a measurable cost.
3. Quantify: "How often does this happen? What does it cost — in time, money, frustration, or missed opportunity?" If the user can't quantify, that's a signal worth noting.
4. Ask about trajectory: "Is this problem getting worse, staying the same, or being slowly solved by existing tools?" A shrinking problem is a red flag.

Do not move on until you have: a specific problem statement, who experiences it, how often, how painful it is, and whether it's growing.

*Personal mode:*

Reframe around the user's own friction.

1. Ask: "What's the specific friction you're trying to eliminate? Walk me through the last time you hit this problem."
2. Quantify: "How often does this come up? How much time or energy does it cost you each time?"
3. Ask: "Have you tried solving this before? What did you try, and why didn't it stick?"

Do not move on until you have: a concrete scenario, how often it occurs, and what previous attempts looked like.

**b) Learning Goals** — Product: skip · Personal: skip · Learning: full

1. Ask: "What specifically do you want to learn from building this? A language, a framework, a concept, a domain?"
2. Probe depth: "What's your current level with [topic]? Complete beginner, some exposure, or comfortable but want to go deeper?"
3. Ask: "Why this project as the vehicle? What about it makes it a good fit for learning [topic]?"
4. Challenge scope: "Is the scope right for learning? Too small and you won't encounter real challenges. Too large and you'll get bogged down in plumbing instead of learning the core concepts."
5. Ask: "What would success look like? What will you know or be able to do after this that you can't do now?"

Do not move on until you have: a specific learning objective, current skill level, why this project fits, and a definition of success.

**c) Audience & Scope** — Product: full · Personal: skip · Learning: skip

1. Based on the problem discussion, *propose* a specific audience persona: "Based on what you've described, your ideal user is [role] at [company type/size] who currently [specific workaround]. Is that right?"
2. Push for hard edges: "What's the smallest version of this audience — the people who'd pay on day one? Not aspirational future users. The desperate ones."
3. Probe current behavior: "What are they doing today to cope? Be specific — which tools, which workarounds, which manual processes?" This directly feeds the competitive landscape.
4. Estimate scale: "Roughly how many people or companies fit this profile? Are we talking thousands, tens of thousands, millions?" If the user doesn't know, note it as a research question.
5. Probe willingness to change: "What would it take for them to switch from their current approach? What's the switching cost — data migration, retraining, workflow disruption?"

Do not move on until you have: a specific persona, their current behavior and tools, an estimate of market size (even rough), and an understanding of switching friction.

**d) Competitive Landscape** — Product: full · Personal: reframed · Learning: reframed

*Product mode:*

Before Claude does automated research in Phase 3, extract what the user already knows. This is critical — it produces the specific names, products, and domains that Phase 3 will investigate.

1. Ask: "Who are the closest existing solutions — the ones your audience is using today or would compare you to? Name specific products, tools, or approaches."
2. For each competitor named: "What do they get right? What do they get wrong? Where do users complain?"
3. Ask about adjacent solutions: "What about tools that aren't direct competitors but solve a related problem? Anything your audience uses that you'd partially replace or integrate with?"
4. Probe for blind spots: "Is there anyone doing this that you might not know about — a startup, an open-source project, a feature inside a bigger product?"
5. Identify the gap: "Based on what you've told me, the gap in the market is [X]. Is that the gap you're targeting, or is it something different?"

Do not move on until you have: a list of specific competitors and adjacent solutions (with names/URLs where possible), the user's understanding of each one's strengths and weaknesses, and a clearly articulated gap.

*Personal mode:*

Focus on what already exists and why it doesn't work for the user.

1. Ask: "What have you tried? Name the specific tools, apps, scripts, or workflows you've used to solve this."
2. For each: "What worked? What didn't? What's the specific thing that made you give up on it?"
3. If the user hasn't tried specific tools, pivot to their mental model of the solution space: "What would you search for if you were looking for something to solve this? What terms would you use?" This produces search terms for Phase 3 and reveals how they conceptualize the problem.
4. Ask: "Is there anything close enough that you'd use if it had one or two changes? Or is the gap fundamental?"

Do not move on until you have: what the user has tried (even if the answer is "not much"), why existing approaches fell short, search terms or names for Phase 3, and whether the gap is incremental or fundamental.

*Learning mode:*

Focus on reference implementations — things to study, not compete with.

1. Ask: "Do you know of any existing projects that do something similar? These don't need to be competitors — they're reference points."
2. Ask: "Are there tutorials, courses, or codebases you plan to learn from? Anything you've bookmarked?"
3. Probe: "What's the hardest part of this project going to be — the part that teaches you the most?"

Do not move on until you have: reference implementations to study and an understanding of where the learning challenge lives.

**e) Core Thesis & Positioning** — Product: full · Personal: simplified · Learning: skip

*Product mode:*

Synthesize everything so far into a precise statement of what this idea actually is and why it wins.

1. Propose a core thesis: "Based on everything you've described, your thesis is: [Audience] currently [current behavior], which fails because [gap]. [Idea] solves this by [mechanism], which is structurally different because [reason]. Does that capture it?"
2. A good core thesis must contain: who, what problem, why existing solutions fail, and what makes this approach structurally better. If any of those are missing or vague, push for them.
3. Refine through back-and-forth until the user agrees the thesis is sharp. If it takes three iterations, that's fine.
4. Test positioning: "If someone asks 'isn't this just [competitor] but [slight difference]?', what's your answer?" If the user can't answer this cleanly, the positioning isn't sharp enough.

Do not move on until you have: a one-to-two sentence thesis that passes the "isn't this just..." test.

*Personal mode:*

Simpler framing — no positioning needed, just clarity on what this needs to do.

1. Propose: "So what you need is [specific tool/automation] that does [X] which nothing else handles because [reason]. Right?"
2. Refine until the user agrees the scope is clear and bounded.

**f) Opportunity & Timing** — Product: full · Personal: skip · Learning: skip

1. Ask: "Why now? What has changed — technologically, culturally, regulatorily, or in the market — that makes this the right moment?"
2. If the answer is vague ("AI is changing everything"), push for specifics: "What specific AI capability that didn't exist 12 months ago makes this possible or better?"
3. Probe the window: "Is this a narrow window that's closing, or a long-term trend? What happens if you're 6 months late?"
4. Ask about tailwinds and headwinds: "What macro trends are working in your favor? What's working against you?"

Do not move on until you have: a specific "why now" rationale, identified tailwinds, and an understanding of timing risk.

**g) MVP / First Version** — Product: full · Personal: simplified · Learning: simplified

*Product mode:*

Define the smallest possible test of the core thesis.

1. Ask: "What is the absolute smallest thing you could build or do to test whether the core thesis is true? Not a product — a test."
2. Push toward something achievable in days or weeks, not months: a landing page, a manual concierge version, a survey, a fake-door test, a spreadsheet prototype.
3. Define success criteria: "What result from this test would make you confident enough to invest more? What result would make you stop?"
4. If the user proposes an MVP that's really a v1 product, push back: "That's a product, not a test. What's the version before that — the one that proves the riskiest assumption?"

Do not move on until you have: a specific MVP with a timeline under 4 weeks and explicit pass/fail criteria.

*Personal mode:*

1. Ask: "What's the first version look like? What's the minimum it needs to do to be useful to you?"
2. Push for scope discipline: "What can you leave out of v1 and add later if you actually use it?"
3. Probe ongoing costs: "What will this cost to keep running — hosting, API fees, domains, tool licenses? Is that worth it for the friction it eliminates?"

*Learning mode:*

1. Ask: "What's the first milestone — the smallest version that teaches you the core concept you're after?"
2. Push for scope: "What can you skip that's just plumbing and doesn't contribute to the learning goal?"
3. Ask: "How will you know you've learned what you set out to learn? What would you build or explain differently afterward?"
4. Probe costs: "Will this require any paid services or tools to build? If so, is there a free tier or alternative that covers the learning goal?"

**h) Assumption Stress Test** — Product: full · Personal: simplified · Learning: simplified

*Product mode:*

Every idea rests on assumptions. Most founders can't name theirs. Surface them, classify them, and identify which ones are load-bearing. This area comes after all substantive sections so it can capture assumptions from problem, audience, competition, thesis, timing, *and* MVP.

1. List every assumption you've identified during the conversation so far. Typically 5-8. Present them all at once — this is the one time you break the one-question rule, because seeing them together reveals how much is unproven.
2. Classify each assumption:
   - **Load-bearing** — if this is wrong, the idea dies. Examples: "the audience will pay for this," "the API we depend on will remain available," "the regulatory environment won't change."
   - **Important but survivable** — if wrong, the idea pivots. Examples: "the primary channel is organic search," "the initial audience is SMBs."
   - **Nice to have** — if wrong, minor impact. Examples: "we can launch in 3 months," "the brand name is available."
3. For each load-bearing assumption, ask: "How would you validate this *before* building anything? What's the cheapest, fastest test?"
4. Flag any assumption the user cannot articulate a validation plan for — these are the biggest risks and should become explicit research questions for Phase 3.

Do not move on until you have: a complete list of assumptions with risk classifications and validation approaches for the critical ones.

*Personal mode:*

Focus on feasibility and time investment, not market risk.

1. List the key assumptions: technical feasibility, time commitment, dependencies on external services/APIs, maintenance burden, ongoing costs.
2. For each: "Is this proven or a guess? What's the risk if it's wrong?"

*Learning mode:*

Focus on prerequisites and scope risk.

1. List assumptions about: prerequisite knowledge, available time, project scope, access to tools/environments.
2. Ask: "Is there anything here where, if you're wrong, the project stalls completely? What's your fallback?"

**i) Gap Analysis & Research Brief** — Product: full · Personal: reframed · Learning: reframed

This is the bridge to Phase 3. Synthesize everything the develop phase uncovered into explicit inputs for research.

*Product mode:*

1. Summarize the open questions — things the user couldn't answer or where the conversation surfaced uncertainty:
   - Unvalidated assumptions (from section h)
   - Unknown market size (from section c)
   - Competitors the user suspects exist but couldn't name (from section d)
   - Demand signals that need verification (from section f)
2. Produce a **research brief** — a concrete list for Phase 3:
   - **Competitors to look up**: specific product names, company names, and domains from section (d)
   - **Communities to check**: subreddits, forums, or groups where the target audience gathers (from section c)
   - **Market data to find**: revenue, funding, user counts for named competitors (from section d)
   - **Trend signals to verify**: the "why now" claims from section (f) — are the tailwinds real?
   - **Gaps to validate**: the specific market gap identified in section (d) — do user complaints and reviews confirm it?
3. Present the research brief to the user: "Here's what I'll investigate in the research phase: [list]. Anything to add or adjust?"

The research brief must contain specific, searchable names and terms — not vague directions like "look into the market." If the develop phase didn't produce specific names, that itself is a finding worth noting.

*Personal mode:*

1. Summarize open questions: tools that might already solve this, technical feasibility unknowns.
2. Produce a research brief with concrete search queries, not just topics:
   - **Existing tools to look up**: products and projects named in section (d), plus search queries derived from the user's vocabulary and mental model of the solution space — verify they don't actually solve the problem
   - **Technical approaches to investigate**: specific libraries, APIs, or patterns that could help, with search queries that target feasibility of the core mechanism
3. Present the brief to the user.

*Learning mode:*

1. Summarize open questions: whether the scope is right, what resources exist.
2. Produce a research brief focused on:
   - **Reference implementations to find**: similar projects, open-source codebases to study
   - **Learning resources to check**: relevant communities, tutorial ecosystems, documentation quality
   - **Difficulty calibration**: are others at a similar level attempting similar projects? What do they report?
3. Present the brief to the user.

### Develop phase wrap-up

Before moving to research, do two things:

1. **Check for idea drift.** Compare the current shape of the idea to the title and spark from capture. If the develop phase significantly reshaped the idea — new scope, different mechanism, shifted focus — update the working title and spark. Present the updated framing to the user: "The idea has evolved since we started. Updated title: [X]. Updated spark: [Y]. Does that capture where we've landed?" Update the scratch file with the new framing.

2. **Synthesize the full picture.** Briefly present the complete develop output back to the user — not area-by-area, but as a coherent summary: the problem, what exists, what this needs to be, what the first version looks like, and the key risks. This is the user's last chance to catch misalignments or contradictions before research begins. Keep it to one paragraph.

## Phase 3: Research

Execute the research brief from Phase 2. The scope of research depends on the mode.

### Available tools

Two primary tools: **WebSearch** for discovery and open-ended questions, **WebFetch** for specific known URLs. Use both. Run calls in parallel where possible.

**WebSearch** — use for:
- Finding competitors, alternatives, and adjacent solutions by name or category
- Discovering community discussions, complaints, and sentiment (e.g., `"{product} vs" site:reddit.com`)
- Validating market claims, trends, and timing signals
- Locating reference implementations, tutorials, and learning resources
- Surfacing tools and solutions the user didn't name

WebSearch is the primary discovery tool. Use it before falling back to specific URLs.

**WebFetch** — use for specific, known URLs when you need structured data from a particular source:

*Competitive analysis:*
- **AlternativeTo** — `https://alternativeto.net/software/{product}/` — Ranked alternatives with popularity signals, pricing models, license types
- **SaaSHub** — `https://www.saashub.com/{product}-alternatives` — Alternatives, pros/cons, social mention tracking across Reddit/HN/dev.to
- **Product Hunt** — `https://www.producthunt.com/products/{product}` — Ratings, review counts, quantified pros and cons from users
- **Trustpilot** — `https://www.trustpilot.com/review/{domain}` — Star ratings, review volume, recurring complaint themes

*Market signals:*
- **Wikipedia** — `https://en.wikipedia.org/wiki/{Company}` — Funding rounds, revenue, user counts, milestones for key competitors
- **SubredditStats** — `https://subredditstats.com/r/{subreddit}` — Subscriber count, activity level, top posts for relevant communities
- **npm trends** — `https://npmtrends.com/{pkg1}-vs-{pkg2}` — Weekly download counts and trends
- **OSSInsight** — `https://ossinsight.io/analyze/{owner}/{repo}` — Stars, forks, commit trends, contributor activity

*Opportunity scanning:*
- **Hacker News Show HN** — `https://news.ycombinator.com/show` — Recent launches and traction
- **Microlaunch** — `https://microlaunch.net/` — Indie product launches with community votes
- **BetaList** — `https://betalist.com/markets/{category}` — Early-stage startups by category
- **Futurepedia** — `https://www.futurepedia.io/ai-tools/{category}` — AI tools by category with ratings

### Domain awareness

The WebFetch URLs above are biased toward SaaS and web products. Not every idea fits that mold. Select research strategies based on the idea's domain:

- **Mobile apps** — Search app stores (WebSearch for "{app} site:apps.apple.com" or "site:play.google.com"), check app review aggregators, look for SDK/framework communities
- **Developer tools / CLI / libraries** — Prioritize npm trends, OSSInsight, GitHub search, Stack Overflow tags, and language-specific package registries (PyPI, crates.io, etc.)
- **Hardware / physical products** — Search for crowdfunding campaigns (Kickstarter, Indiegogo), maker communities, teardown blogs, component supplier ecosystems
- **B2B enterprise** — Look for analyst reports (Gartner, G2), LinkedIn company pages, case studies, industry conference talks
- **Content / media / education** — Check platform-specific metrics (YouTube channels, podcast directories, course platforms like Udemy/Coursera), newsletter directories
- **Services / consulting** — Search for freelancer marketplaces, agency directories, professional communities, pricing benchmarks

Skip tools that don't fit. Use WebSearch to fill gaps when no specific URL template applies.

**Suggested manual follow-ups** (substitute actual terms from the research brief into URLs):
- **Ahrefs Traffic Checker** (`https://ahrefs.com/traffic-checker/`) — Competitor traffic estimates
- **Acquire.com** (`https://app.acquire.com/`) — Startups for sale, valuations, what's failing
- **Google Trends** (`https://trends.google.com/trends/explore?q={query}`) — Search interest over time
- **AnswerThePublic** (`https://answerthepublic.com/`) — Questions people ask, reveals pain points
- **SEO Review Tools** (`https://www.seoreviewtools.com/seo-competitor-analysis/`) — Compare up to 10 domains

When writing these into the output document, replace `{query}`, `{product}`, and other placeholders with actual terms from the research brief. For example: `https://trends.google.com/trends/explore?q=database+migration+cli`.

### Research by mode

**Product mode — full research:**

1. Execute every item in the research brief from Phase 2
2. Use WebSearch to discover competitors, alternatives, and community sentiment for each item in the brief
3. Use WebFetch with competitive analysis URLs for each named competitor
4. Use market signal tools for audience sizing and trend validation
5. Use opportunity scanning to spot recent entrants or adjacent launches
6. Provide suggested manual follow-ups with pre-filled URLs (actual terms substituted)
7. Synthesize into a Landscape section:
   - **Competitor map** — who exists, strengths/weaknesses, market position
   - **Market signals** — growth indicators, community size, funding, sentiment
   - **Gap validation** — do user reviews and complaints confirm the gap from Phase 2?
   - **Timing validation** — do the data support the "why now" rationale?
   - **Opportunity assessment** — how attractive is this space?
8. Call out contradictions: "You said the main gap is [X], but reviews suggest users actually care more about [Y]."

**Personal mode — focused research:**

1. Execute the research brief from Phase 2
2. Use WebSearch to look up the existing tools the user named — verify whether they truly can't solve the problem, or if the user missed a feature or configuration
3. Use WebSearch to find tools the user *didn't* name — are there solutions they haven't tried?
4. If the project involves APIs or external services, check availability and limitations
5. Synthesize into a shorter Landscape section:
   - **Existing solutions** — what's out there, what it does and doesn't cover
   - **The real gap** — confirmed: nothing handles this, OR discovered: [tool] actually does this if configured correctly
6. Be honest: if research reveals an existing tool that solves the problem, say so. "Before you build this — [tool] appears to do exactly what you described. Have you tried [specific feature]?"

**Learning mode — reference research:**

1. Execute the research brief from Phase 2
2. Use WebSearch to find reference implementations: open-source projects, tutorials, courses, blog posts that build similar things
3. Use WebSearch to check community activity: are others learning this? What do beginners report as the hard parts?
4. Assess ecosystem maturity: is the documentation good? Are there active forums for help?
5. Synthesize into a Resources section:
   - **Reference implementations** — projects to study, with links
   - **Learning resources** — tutorials, documentation, courses
   - **Community** — where to get help, activity level
   - **Difficulty signals** — what others at similar levels report about the hard parts

### Research behavior (all modes)

- **Start with the research brief.** Do not run tools at random.
- Choose tools that fit the domain. Not every tool applies to every idea.
- If a fetch fails or returns no useful data, skip it. Do not report failures.
- Present findings to the user before moving to evaluation. Ask: "Anything here surprise you, or anything I should dig deeper on?"

## Phase 4: Evaluate

Score the idea using the criteria appropriate to the mode. Base scores on evidence from the develop dialogue and research phase — not gut feeling.

### Product mode criteria

| Criterion | Weight | What to score |
|-----------|--------|---------------|
| **Impact** | 0.25 | Problem size, pain intensity, number affected, willingness to pay or change behavior |
| **Feasibility** | 0.20 | Technical complexity, unknowns, dependencies, regulatory barriers |
| **Effort** | 0.20 | Time to MVP, resources needed, opportunity cost. Inverted: 10 = very low effort |
| **Market Fit** | 0.20 | Evidence from research — competitor traction, community size, trends, timing |
| **Novelty** | 0.15 | Differentiation from existing solutions, unique insight, defensibility |

Weighted score: sum of (score × weight), rounded to one decimal.

Verdicts:
- **Promising** — weighted score >= 7.0 AND no individual criterion below 4
- **Needs Work** — weighted score 5.0–6.9, OR any individual criterion below 4
- **Weak** — weighted score < 5.0

### Personal mode criteria

No weights — just honest scores with rationale.

| Criterion | What to score |
|-----------|---------------|
| **Utility** | How much does this improve your workflow or daily life? Is the friction worth eliminating? |
| **Feasibility** | Can you build this with your current skills and tools? Any hard unknowns? |
| **Effort** | How long to a working version? Days, weeks, months? Is it worth your time? Inverted: 10 = very low effort |
| **Gap** | Does something close enough already exist? Did research surface a tool you missed? 10 = nothing adequate exists |

Verdicts:
- **Build it** — no criterion below 5, and at least two scores of 7 or above
- **Maybe** — any criterion below 5, or all scores clustered in the 5–7 range with no standout
- **Skip it** — Gap below 4 (something adequate already exists) or Utility below 4 (not worth the friction it eliminates)

### Learning mode criteria

No weights — just honest scores with rationale.

| Criterion | What to score |
|-----------|---------------|
| **Learning Value** | Does this project teach what you actually want to learn? Will you encounter the hard parts, or just plumbing? |
| **Feasibility** | Is this within reach given your current skill level? Challenging but achievable, or likely to stall? |
| **Effort** | Is the scope right? Too small teaches nothing; too large means you never finish. Inverted: 10 = very low effort |
| **Novelty** | Will you learn something genuinely new, or repeat what you already know in a slightly different context? |

Verdicts:
- **Go for it** — right project for the learning goal, well-scoped
- **Scope it down** — good idea but too ambitious; suggest a smaller version that still teaches the core
- **Find a better project** — this won't teach what you want, or the scope doesn't match the goal

### Scoring rules (all modes)

- Each criterion: score 1-10 with a one-sentence rationale
- **Be honest.** If the idea is mediocre on a dimension, say so. If the differentiation section was vague hand-waving, the Novelty score should reflect that.
- **Ground in evidence.** Reference specific findings from the develop dialogue and research phase.

### Assessment (all modes)

Write four things after the scores:
1. **Assessment** — 2-3 sentence honest synthesis. Not cheerleading. If the idea is mediocre, say so directly.
2. **Key Risk** — The single biggest thing that could derail this
3. **Verdict** — One of the verdict labels for the active mode
4. **What Would Change This** — If the verdict is not the best outcome for the mode (i.e., not "Promising", "Build it", or "Go for it"), write 1-2 sentences identifying the specific change — a narrower scope, a different audience, a validated assumption — that could upgrade the verdict. If the verdict is already the best outcome, skip this.

Present the full evaluation to the user before writing the document.

## Phase 5: Output

Write a polished markdown document containing everything from the session.

1. Use the output path established during Capture.
2. Write the document using the Write tool. Include only the sections relevant to the mode. Use the user's language throughout.
3. Delete the scratch file after the document is written successfully.

**Product mode document:**

```markdown
---
date: YYYY-MM-DD
mode: product
verdict: <Promising / Needs Work / Weak>
---

# <Idea Title>

> <One-line spark>

## Problem

<Root problem, who experiences it, frequency, severity, trajectory>

## Audience

<Specific persona, current behavior and tools, estimated scale, switching friction>

## Competitive Landscape

<Named competitors with strengths/weaknesses, adjacent solutions, identified gap>

## Core Thesis

<The refined thesis that passes the "isn't this just..." test>

## Assumptions

### Load-bearing
- <Assumption> — <validation approach>

### Important
- <Assumption> — <validation approach>

### Nice to have
- <Assumption> — <validation approach>

## Opportunity & Timing

<Why now, specific enablers, tailwinds, headwinds, window assessment>

## MVP

<Specific test, timeline, pass/fail criteria>

## Open Questions

- <Question>
- ...

## Landscape

### Competitors
<Competitor map from research>

### Market Signals
<Community sizes, growth trends, funding, traffic>

### Gaps & Opportunities
<Where the market is underserved>

### Suggested Follow-ups
<Pre-filled URLs for manual research, with actual search terms substituted>

## Evaluation

| Criterion | Score | Weight | Rationale |
|-----------|-------|--------|-----------|
| Impact | N | 0.25 | <one sentence> |
| Feasibility | N | 0.20 | <one sentence> |
| Effort | N | 0.20 | <one sentence> |
| Market Fit | N | 0.20 | <one sentence> |
| Novelty | N | 0.15 | <one sentence> |

**Weighted Score: N.N**

**Assessment:** <honest synthesis>

**Key Risk:** <single biggest threat>

**Verdict:** <Promising / Needs Work / Weak>

**What Would Change This:** <if not Promising — what specific change could upgrade the verdict>

## Next Steps

1. <Most important action — typically validating the riskiest load-bearing assumption>
2. <Second action>
3. <Third action>
```

**Personal mode document:**

```markdown
---
date: YYYY-MM-DD
mode: personal
verdict: <Build it / Maybe / Skip it>
---

# <Idea Title>

> <One-line spark>

## Problem

<The friction, how often it occurs, what you've tried before>

## What Exists

<Tools tried and why they fell short, the real gap>

## Solution

<What this needs to do, scope boundaries>

## Assumptions

- <Assumption> — <risk if wrong>
- ...

## First Version

<What v1 looks like, what's deferred, estimated ongoing costs if any>

## Open Questions

- <Question>
- ...

## Existing Solutions

<Research findings — what's out there, what was missed or confirmed>

## Evaluation

| Criterion | Score | Rationale |
|-----------|-------|-----------|
| Utility | N | <one sentence> |
| Feasibility | N | <one sentence> |
| Effort | N | <one sentence> |
| Gap | N | <one sentence> |

**Assessment:** <honest synthesis>

**Key Risk:** <single biggest concern>

**Verdict:** <Build it / Maybe / Skip it>

**What Would Change This:** <if not Build it — what specific change could upgrade the verdict>

## Next Steps

1. <Most important action — typically building the first version or validating a key assumption>
2. <Second action>
3. <Third action>
```

**Learning mode document:**

```markdown
---
date: YYYY-MM-DD
mode: learning
verdict: <Go for it / Scope it down / Find a better project>
---

# <Idea Title>

> <One-line spark>

## Learning Goal

<What you want to learn, current level, why this project>

## What Exists

<Reference implementations, things to study>

## The Hard Parts

<Where the learning challenge lives, what others report>

## Assumptions

- <Assumption> — <risk if wrong>
- ...

## First Milestone

<Smallest version that teaches the core concept, definition of success>

## Open Questions

- <Question>
- ...

## Resources

### Reference Implementations
<Projects to study>

### Learning Resources
<Tutorials, docs, courses>

### Community
<Where to get help>

## Evaluation

| Criterion | Score | Rationale |
|-----------|-------|-----------|
| Learning Value | N | <one sentence> |
| Feasibility | N | <one sentence> |
| Effort | N | <one sentence> |
| Novelty | N | <one sentence> |

**Assessment:** <honest synthesis>

**Key Risk:** <single biggest concern>

**Verdict:** <Go for it / Scope it down / Find a better project>

**What Would Change This:** <if not Go for it — what specific change could upgrade the verdict>

## Next Steps

1. <Most important action — typically the first tutorial, setup step, or reference implementation to study>
2. <Second action>
3. <Third action>
```

3. Confirm: "Document saved to [path]."

## Session Resilience

The develop phase can produce many exchanges, and long sessions risk hitting context limits before the output phase. To guard against lost work:

### Checkpointing

After completing each phase (Capture, Develop, Research, Evaluate), save a scratch file with the accumulated state so far. Use the Write tool to save to a file next to the eventual output — e.g., if the output will go to `./ideas/smart-home-dashboard.md`, save the scratch file to `./ideas/.smart-home-dashboard.scratch.md`.

The develop phase is long enough that a single end-of-phase checkpoint risks losing work. Append to the scratch file after every two completed develop areas, not just at the end of the phase.

The scratch file is a working document, not polished output. It should contain:
- The idea title, spark, and mode (after Capture)
- Raw notes from each completed develop area (appended incrementally during Develop)
- Research findings (after Research)
- Scores and assessment (after Evaluate)

Ask for the output path during Capture (instead of waiting until Phase 5) so checkpointing can begin immediately.

### Recovery

If the user invokes `/ideate:ideate` and a scratch file exists at the intended output path, ask: "I found notes from a previous session for [title]. Want to pick up where you left off, or start fresh?" If resuming, read the scratch file and continue from the next incomplete phase.

### Cleanup

Phase 5 (Output) writes the final document and deletes the scratch file. If the user abandons the session, the scratch file remains as a recovery point.

## Behavior Principles

- Run all phases in order within one conversation when possible. If the session is interrupted, the scratch file preserves progress.
- The capture phase is zero-friction — get the idea on paper fast.
- The develop phase is high-friction by design. It is a conversation, not a form. Take as many exchanges as needed.
- The research phase is opportunistic — use what works, skip what doesn't, never block on a failed fetch or search.
- The evaluate phase is Claude's honest opinion. Do not soften scores to be encouraging. The user is here for truth, not validation.
- Preserve the user's language and phrasing throughout the document. Do not sanitize their words into corporate-speak.
- Present findings at the end of each phase before moving to the next. Give the user a chance to redirect.
