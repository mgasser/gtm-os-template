---
name: linkedin-post
description: Writes a single, finished LinkedIn post in your brand voice for exactly one buyer persona from personas.md. Required input is a persona choice plus a pain anchor or insight. Loads strategy/linkedin-rules.md + personas.md + positioning.md + voice-guide.md. Output is copy-paste-ready markdown in outputs/linkedin/{topic-slug}-linkedin.md, with a quality-gate checklist at the end. NOT for extracting angles/topics only (use linkedin-insights for that).
---

# LinkedIn Post Writer

Writes one LinkedIn post that pays into your positioning. Addresses exactly one persona. Follows the voice-layer and the Pain-Pop-Proof argument discipline.

---

## Context consumed (required)

| File | For |
|---|---|
| `strategy/linkedin-rules.md` | Channel voice-layer, structure, hard rules, quality gate |
| `strategy/personas.md` | Your personas with language, pains, objections, decision criteria |
| `strategy/positioning.md` | Market narrative, category, differentiation, Always-Use phrases |
| `strategy/voice-guide.md` | Banned terms, anti-patterns, style rules, customer anonymization |

Load nothing beyond this. In particular **not** `competitive-landscape.md`, `icp.md`, or the full `knowledge-base.md` — they don't belong in the LinkedIn writing context.

Optional, if present and relevant:
- `customer-intelligence/insights/*.json` (for verbatim pain language)
- `proof-library/case-studies/*.md` (for proof numbers)

If `personas.md` / `positioning.md` / `voice-guide.md` don't exist yet, run `/setup-strategy` + `/sync-context` first.

---

## Inputs (ask the user if not given)

1. **Persona** — exactly one from `personas.md`. If the user is unsure, have them describe the pain anchor, then map it to a persona.
2. **Angle / insight / pain anchor** — what's the trigger? Options:
   - A concrete moment (customer call, sales conversation, board question).
   - A data point (study, your own number, market observation).
   - A position / counter-thesis to conventional wisdom.
3. **Stage** — which offer/CTA fits this reader's readiness? Map to the persona's row in `linkedin-rules.md § Outro call`.
4. **Optional: required proof/numbers** (your own case studies, linkable sources).

If input is missing: ask once, then don't keep guessing. No generic post without a clear persona.

---

## Workflow

### Step 1 — Load the persona profile

Read the chosen persona fully from `personas.md`:
- Language (pain points verbatim, in the persona's own first person)
- Decision criteria
- Objections
- The "messaging that lands" block

Use that language verbatim or paraphrased in the post. No marketing translation.

### Step 2 — Pick an Always-Use phrase

From `linkedin-rules.md § Always-Use phrase pool` (sourced from your `positioning.md`), pick one canonical phrase that fits the thesis. It becomes the quotable thesis (structure point 4). Not necessarily verbatim, but recognizable as an anchor.

### Step 3 — Write the hook

One sentence. Number, position, or tension. Check against `linkedin-rules.md § Hook anti-patterns`. Use `voice-guide.md` examples as the style reference.

### Step 4 — Intro + background

2-3 short paragraphs. The concrete friction the hook names. Real moments (a call, a board meeting, a tool demo), not abstract strategy. Sentence length per `voice-guide.md`.

### Step 5 — Thesis

One sentence. Quotable. Fed by the Always-Use pool. The line that sticks.

### Step 6 — Arguments (2-4) in Pain-Pop-Proof

One block per argument, clearly separated:

```
Pain.  [Concrete pain in the persona's language, optionally a verbatim quote.]
Pop.   [The position. What holds instead.]
Proof. [Number, case study, linked source.]
```

For customer mentions: check anonymization per `voice-guide.md § Customer anonymization`. Only named customers with explicit permission.

### Step 7 — Outro with loop-back + call

- Close the loop back to the intro (pick up the image, turn it).
- A concrete call from the persona table in `linkedin-rules.md § Outro call`.
- No engagement-begging.

### Step 8 — Quality gate

Run the checklist from `linkedin-rules.md § Quality gate`. Tick each item **explicitly** in the output under the post, as a markdown checklist. Fix open items before saving, or surface them to the user.

### Step 9 — Save

Output path: `outputs/linkedin/{topic-slug}-linkedin.md`

Topic-slug: short kebab-case from the hook's core (max 5 words).

---

## Output format

The markdown file has two parts:

```markdown
# {Topic-Slug}

**Persona:** {name from personas.md}
**Stage:** {which offer/CTA stage}
**Always-Use phrase:** {which phrase carries the thesis}
**Proof:** {list of cited sources / case studies}

---

## Post (LinkedIn-ready)

{The finished post text, copy-paste-ready for LinkedIn, no markdown markup in the body.}

---

## Quality gate

- [x] Persona explicitly named
- [x] Hook with no run-up, no anti-pattern
- [x] Always-Use phrase recognizable as thesis anchor
- [x] Every argument in Pain-Pop-Proof
- [x] Every factual claim has a source
- [x] Punctuation/spelling per voice-guide.md
- [x] No banned terms (against voice-guide.md § Banned terms)
- [x] No hedging without reason
- [x] Sentence length per voice-guide.md (exceptions marked)
- [x] Customer anonymization checked
- [x] Outro call matches persona + stage
- [x] Max 3 hashtags, no "PS:", no engagement-begging

## Notes

{Optional: variant hooks, A/B options, carousel extension}
```

---

## Anti-patterns (what this skill does **not** do)

- **No multi-persona posts.** Exactly one persona. Two audiences = two separate posts.
- **No auto-hashtag spam.** Max 3, semantically relevant.
- **No LLM filler.** "In today's fast-paced world", "it's important to understand", "let's dive in". Cut on sight.
- **No US-hypergrowth vocabulary** ("crushing it", "10x growth", "next-level").
- **No engagement-begging** as outro.
- **No pseudo-study language** ("studies show that…"). Name the source or cut the claim.
- **No auto-approval.** If the quality gate doesn't pass clean: fix it, or surface the open items to the user.

---

## Relationship to other skills

- **`/linkedin-insights`** extracts angles from `customer-intelligence/`. This skill consumes those angles as input. Insights first, then posts.
- **`/extract-insights`** produces the verbatim quotes reused here as pain language.
- **`/sync-context`** must have run once so `personas.md` / `positioning.md` / `voice-guide.md` are current.
- No link to `/seo-pipeline` — LinkedIn posts don't run through the 6-stage pipeline gate.

---

## When **not** to use this skill

- When only topics/angles are needed, not a finished post → `/linkedin-insights`.
- When a long-form article or newsletter is wanted → `/seo-pipeline`.
- When no clear persona choice is possible → don't start. Ask the user, or run `/linkedin-insights` first.
