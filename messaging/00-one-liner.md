---
id: one-liner
title: One-Liner
order: 0
required: true
status: empty
lang: en
derives_from:
  - strategy/positioning.md
  - strategy/icp.md
  - strategy/personas.md
  - strategy/voice-guide.md
updated: null
---

# One-Liner

> One sentence that says who you help, what problem you remove, and the result they get. Every other file in this canvas inherits the audience, problem, and tone you lock in here.

## Why this matters

If a stranger reads one line and cannot tell whether you are for them, you have lost them. The one-liner is the compression test for your whole story. If you cannot say it in a sentence, the positioning underneath is not clear yet. Get this right and the rest of the canvas writes itself; get it wrong and every downstream file drifts.

## Claude will ask

1. **Target audience** — who exactly is this for? Be specific: role, company type, stage, size. "B2B companies" is not an audience. "Heads of Customer Success at Series B vertical-SaaS companies, 50-200 employees" is.
2. **Problem** — what painful, expensive, recurring problem does this audience have *today*? In their words, not yours.
3. **Solution** — what do you do about it? The mechanism, in plain language. No category jargon.
4. **Result** — what measurable outcome do they get? A number, a removed cost, a recovered hour. Not "efficiency."
5. **Tone of voice** — how do you sound when you say it? Pull from `voice-guide.md` if it exists.

## Pull from your workspace

- `strategy/positioning.md` → the market narrative and category (informs Problem + Solution).
- `strategy/icp.md` → firmographics and qualifying signals (informs Target audience).
- `strategy/personas.md` → the buyer's own language for the pain (informs Problem wording).
- `strategy/voice-guide.md` → tone adjectives, banned terms, always-use phrases (informs Tone of voice).

If those files are empty, run `/setup-strategy` and `/sync-context` first.

## Fill this in

### Target audience
<!-- fill: Role + company type + stage + region. Specific enough to build a prospect list. -->

### Problem
<!-- fill: The recurring, expensive pain — in the buyer's words. One sentence. -->

### Solution
<!-- fill: What you do about it, plain language, no category jargon. One sentence. -->

### Result
<!-- fill: The measurable outcome. A number or a removed cost. One sentence. -->

### Tone of voice
<!-- fill: 3-5 adjectives + one example sentence written in that voice. -->

### Assembled one-liner
<!-- fill: Combine the above into ONE sentence. Try this scaffold and then cut every word that does not earn its place:
"We help [target audience] [achieve result] by [solution] — so they stop [problem]."
Pick the variant that survives being read aloud. -->

## Quality bar

**Strong (specific, measurable, audience-clear):**
> "We help CS leaders at Series B vertical SaaS cut customer onboarding from 6 weeks to 4 days with templated automation — so their team scales accounts without scaling headcount."

*(Example uses a fictional company, "Acme". Replace with your own.)*

**Weak (vague, no audience, no result):**
> "We are a next-generation platform that leverages AI to deliver seamless, end-to-end revenue growth for modern businesses."

Test it three ways:
- **Audience test** — can a reader tell in 3 seconds if it is for them?
- **Result test** — is there a number or a concrete removed cost?
- **Voice test** — does it sound like a person who has done the job, not a brochure?
