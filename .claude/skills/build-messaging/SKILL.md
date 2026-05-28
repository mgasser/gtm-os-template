---
name: build-messaging
description: Walks a user through the messaging canvas (messaging/00-one-liner.md … 08-the-ask.md) file by file, interactively. Asks each file's guiding questions, drafts concrete answers from the user's strategy/ context, and on approval writes the answer into the <!-- fill --> regions, bumping frontmatter status (empty → draft → complete) and updated. Use after /setup-strategy and /sync-context, when a forker wants to build their buyer-facing narrative. Start at the one-liner; everything downstream inherits its audience, problem, and tone. NOT for internal strategy modules (use /setup-strategy) and NOT for writing finished posts (use /linkedin-post).
---

# Build Messaging Canvas

Guides a user through filling `messaging/` after they fork the repo. One file at a time, concrete and practical, with drafts pulled from their existing context.

---

## Context Consumed

| File / dir | Why |
|---|---|
| `messaging/*.md` | The canvas files to fill. Read frontmatter for `order`, `status`, `derives_from`. |
| `strategy/positioning.md` | Market narrative, category, differentiators |
| `strategy/icp.md` | Target audience firmographics |
| `strategy/personas.md` | Buyer language, criteria, objections |
| `strategy/voice-guide.md` | Tone, banned terms, always-use phrases |
| `strategy/competitive-landscape.md` | Alternatives and competitor claims |
| `proof-library/case-studies/` | Quantified proof points |
| `customer-intelligence/internal-sessions/` | **Transcript input** — internal positioning sessions to fill the canvas from |
| `customer-intelligence/interviews/`, `customer-intelligence/transcripts/` | Verbatim buyer language (if present) |

Read a file's `derives_from` list to know which context to load for that specific file. Do not load everything for every file.

## Two input modes

This skill works with or without a transcript. Detect at the start and tell the user which mode you are in.

- **Interactive mode** (no transcript): ask each file's guiding questions in conversation, draft from `strategy/` context.
- **Transcript mode** (a session exists in `customer-intelligence/internal-sessions/`, or the user points to one): read the transcript first, then for each canvas file draft answers **from what the user actually said**, quoting their words. Only ask follow-up questions where the transcript is silent or vague. This is the fastest path: record one internal positioning session, drop it in `internal-sessions/`, run this skill, review the drafts.

In transcript mode, attribute drafts to their source ("from your session, ~12:30: '…'") so the user can verify. Never invent a quote the transcript does not contain.

---

## Preflight

1. Check for a transcript in `customer-intelligence/internal-sessions/` (or one the user names). If present → **transcript mode**. If not → **interactive mode**. State which.
2. Check `strategy/knowledge-base.md` exists and the derived modules are present. If not, tell the user to run `/setup-strategy` then `/sync-context` first — unless a transcript can supply the missing context. The canvas needs real input from somewhere; without strategy files or a transcript you would invent it.
3. List `messaging/*.md`, sort by frontmatter `order`. Report current status of each (empty / draft / complete).
4. Resume at the first non-complete file, unless the user names a file.

---

## Workflow (per file, in `order`)

For each canvas file, starting at `00-one-liner.md`:

1. **Open** the file. Read its `## Why this matters`, `## Claude will ask`, and `## Fill this in` regions.
2. **Load context** named in that file's `derives_from`. In transcript mode, also pull the relevant passages from the session transcript.
3. **Source the answers:**
   - *Transcript mode:* extract what the user already said about this file's questions, quoting them. Ask follow-ups only where the transcript is silent or vague.
   - *Interactive mode:* ask the file's guiding questions, one cluster at a time. Conversational, not a form dump.
4. **Draft** a concrete answer for each `<!-- fill -->` region, grounded in the loaded context. Always propose; never leave the user staring at a blank. Mark clearly what is your suggestion, what is from the transcript (with timestamp/quote), and what is the user's live input.
5. **Confirm** — show the draft, let the user edit or accept. Hold to the file's `## Quality bar`. Push back on vague or feature-only answers.
6. **Write** the approved text into the `<!-- fill -->` regions only. Do not touch guidance sections, `id`, or headings.
7. **Update frontmatter:**
   - `status: draft` once any region has real content.
   - `status: complete` once every region in that file meets the quality bar.
   - `lang:` the workspace language ISO code (see Language rule below).
   - `updated:` today's ISO date.
8. **Cross-check downstream:** the one-liner's audience/problem/tone constrain every later file. Differentiated-value points must map to perfect-world characteristics; proof points must map to value points. Flag mismatches.
9. **Move on** to the next file. Offer to stop anytime; progress is saved in the files themselves.

---

## Rules

- **One file at a time.** Do not batch-fill the whole canvas silently. Each file gets its conversation.
- **Always draft from context.** "I don't know, what do you think?" is not allowed. Propose, grounded in `strategy/`, then refine.
- **Concrete over abstract.** Numbers, names, buyer language. Reject "efficiency," "seamless," "powerful." Apply `voice-guide.md` banned terms.
- **Edit only inside `<!-- fill -->` regions.** The guidance, quality bar, and frontmatter keys (except `status`/`updated`) are the stable contract software depends on. Never rename files or change `id`.
- **Respect optional.** `07-objections.md` is `required: false`. Offer it, but the canvas can be "ready" without it.
- **Language.** Determine the workspace language from `voice-guide.md` (its locale/spelling rules) or, if unclear, ask once at the start. Write all `<!-- fill -->` content in that language and set each file's `lang` frontmatter to the matching ISO code (`en`, `de`, `fr`, …). Leave the guidance sections, headings, and quality-bar examples in English — they are template scaffolding, not output. In transcript mode, fill in the transcript's language unless the user says otherwise.
- **Voice is locked in `00-one-liner.md`.** Every later draft uses that tone.

---

## Definition of done

The canvas is ready when every `required: true` file has `status: complete`. Report the final status table and tell the user the next step: commit and push to their fork, then connect the repo in GTM OS to render and edit it.

---

## Relationship to other skills

- Run **after** `/setup-strategy` + `/sync-context` (those build the `strategy/` context this reads).
- Feeds **`/linkedin-post`**, **`/seo-pipeline`**, outbound: the canvas is the buyer-facing source they reference.
- Different from `/setup-strategy`: that builds internal strategy; this builds the external narrative on top of it.
