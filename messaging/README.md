# Messaging Canvas

The customer-facing narrative for your B2B software company. One file per part of the story. Fork it, fill it with Claude Code, render and edit it in GTM OS.

This canvas is the bridge between your internal strategy (`strategy/`) and everything a buyer ever reads: your website, your sales deck, your outbound, your AI agents. Every file here is a stable, machine-readable contract so software can render and edit it without breaking.

---

## The 9 files (fill in this order)

| # | File | Question it answers |
|---|---|---|
| 0 | `00-one-liner.md` | In one sentence: who do you help, what problem goes away, what result do they get? |
| 1 | `01-insight.md` | What do you understand about the situation, customers, and solutions that other vendors do not? |
| 2 | `02-alternative-approaches.md` | What else could a customer do about this job, and what are the pros and cons? |
| 3 | `03-perfect-world.md` | What would a perfect solution for your target customer look like? |
| 4 | `04-introduction.md` | How do you introduce the company and the solution? |
| 5 | `05-differentiated-value.md` | What is your differentiated value, and which features enable it? |
| 6 | `06-proof.md` | What is the proof you can do what you say? |
| 7 | `07-objections.md` | (Optional) How do you handle migration, onboarding, and pricing objections? |
| 8 | `08-the-ask.md` | What do you want the prospect to do next? |

Start at `00-one-liner.md`. Everything downstream inherits the audience, the problem, and the tone you lock in there.

---

## How each file is structured

Every file follows the same shape so both humans and software can rely on it.

```
---
id: one-liner          # stable identifier, never rename
title: One-Liner       # display name in the UI
order: 0               # render order
required: true         # false = optional section (objections)
status: empty          # empty | draft | complete
lang: en               # ISO code — language of the FILLED content (guidance stays English)
derives_from:          # workspace files that inform this section
  - strategy/positioning.md
updated: null          # ISO date, set on edit
---

# Title
> One-line description of what this file holds.

## Why this matters        ← fixed guidance, do not edit
## Claude will ask          ← the interactive questions on fork
## Pull from your workspace ← context hints (which strategy/ files to read)
## Fill this in             ← THE editable content (software targets this)
## Quality bar              ← good vs weak examples
```

The editable content lives only under **`## Fill this in`**, inside `<!-- fill: ... -->` markers. Everything else is guidance and stays put.

---

## The machine contract (for GTM OS and other tools)

Software treats this folder as a small database backed by git:

1. **Discovery** — list `messaging/*.md`, sort by frontmatter `order`.
2. **Render** — show `title`, render the `## Fill this in` body, badge each file with `status`, display content in its `lang`.
3. **Completeness** — a canvas is "ready" when every `required: true` file has `status: complete`.
4. **Edit** — write only inside the `<!-- fill -->` regions, in the file's `lang`. Bump `updated`, set `status`.
5. **Never** touch `id`, the guidance sections, or rename files. Those are the stable schema.

Because the source of truth is plain markdown in git, the canvas stays readable on GitHub, diffable in pull requests, and editable by any agent.

**Language.** `lang` is the language of the *filled* content (default `en`). The guidance, quality-bar examples, and headings stay English so the template stays universal. To build a German canvas, set `lang: de` and fill the `<!-- fill -->` regions in German — `/build-messaging` does this for you when your workspace language is German.

---

## The loop: fork → fill → render → edit

```
1. FORK        Fork this repo into your own GitHub account.

2. FILL        Open in Claude Code (or Codex). Run /build-messaging.
               Two ways to fill:
                 a) Interactive — it asks each file's questions and drafts
                    answers from your strategy/ context.
                 b) From a transcript — record one internal positioning
                    session, drop it in customer-intelligence/internal-sessions/,
                    and the skill drafts every file from what you actually said.
               You approve or rewrite. Each file flips status:
               empty → draft → complete.

3. COMMIT      Commit and push to your fork. GitHub now renders the canvas
               as readable docs. Pull requests show every change as a diff.

4. CONNECT     In GTM OS, add your forked repo and grant write access
               (GitHub App). GTM OS reads the frontmatter + sections and
               renders the canvas in the UI.

5. EDIT        Edit a section in GTM OS. GTM OS opens a pull request against
               your repo with the change scoped to the <!-- fill --> region.
               You review, merge, done. Markdown stays the single source of
               truth; the software is just a nicer window onto it.
```

No database to sync. No export step. The repo *is* the state. Software reads and proposes; you merge.

---

## Releasing this as a template for other B2B SaaS

To turn this into a clean starting point others can fork:

1. **Mark it a GitHub Template repo** (Settings → Template repository). "Use this template" gives forkers a clean history.
2. **Ship every file at `status: empty`** with the guidance and quality-bar examples intact, and the `<!-- fill -->` regions blank. The structure teaches; the content is theirs.
3. **Keep `strategy/templates/`** so the upstream context (ICP, personas, positioning, voice) can be built first. The messaging canvas reads from it.
4. **Pin the schema.** The frontmatter keys and section headings are the contract GTM OS depends on. Document them (this file) and don't change them between releases.
5. **One command to start:** the forker opens Claude Code and runs `/build-messaging`. That is the whole onboarding.

---

## Relationship to `strategy/`

`strategy/` is your internal source of truth (knowledge-base + derived modules). `messaging/` is the external narrative built on top of it.

```
strategy/positioning.md, icp.md, personas.md, voice-guide.md
        │  (inform, via derives_from)
        ▼
messaging/00-one-liner.md … 08-the-ask.md   ← the buyer-facing story
```

Build `strategy/` first (`/setup-strategy` → `/sync-context`). Then build `messaging/` (`/build-messaging`). The canvas pulls real ICP, persona, and voice data instead of inventing it.
