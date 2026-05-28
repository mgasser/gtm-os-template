# LinkedIn Voice-Layer

> Channel-specific application of `voice-guide.md` + `positioning.md` to LinkedIn. Loaded by the `/linkedin-post` skill together with `personas.md`. Not a replacement for voice-guide.md — its LinkedIn specialization. Generate `voice-guide.md`, `positioning.md`, and `personas.md` first via `/setup-strategy` + `/sync-context`; this layer reads from them.

---

## Scope

These rules apply to every LinkedIn post you publish, founder-led or company. On conflict with `voice-guide.md`, voice-guide.md wins. This file only adds what is LinkedIn-specific.

---

## Required step before every post: pick one persona

Every post addresses exactly one persona from `personas.md`. No universal posts. The persona choice drives:

- **Language** (each persona's own idiom and pains).
- **Pain anchor** (the specific cost that persona feels).
- **Outro call** (see below).

Build this table from your own `personas.md` — one row per persona:

| Persona | Language | Typical pain anchors | Default call |
|---|---|---|---|
| [Persona A name] | [their idiom] | [their top 2-3 pains] | [matching offer/CTA] |
| [Persona B name] | [their idiom] | [their top 2-3 pains] | [matching offer/CTA] |
| [Persona C name] | [their idiom] | [their top 2-3 pains] | [matching offer/CTA] |

---

## Sources (for banned terms, style, anonymization)

These rules are referenced, not duplicated. Load each post with:

- `strategy/voice-guide.md § Banned terms` (your canonical list with alternatives)
- `strategy/voice-guide.md § Anti-patterns`
- `strategy/voice-guide.md § Style Rules` (sentence length, active voice, spelling, punctuation, when to use bullets)
- `strategy/voice-guide.md § Customer anonymization` (what to keep vs. remove; named exceptions)
- `strategy/voice-guide.md § Writing disciplines` (Feature → Benefit → Proof)

---

## Always-Use phrase pool (canonical thesis anchors)

Every post builds its thesis from at least one canonical phrase, so LinkedIn pays into the same positioning everything else reads from.

Pull these from your `positioning.md` (the recurring phrases that appear across your website, deck, and outbound). List them here once filled:

- [your canonical phrase 1]
- [your canonical phrase 2]
- [your canonical phrase 3]

Not every phrase verbatim. But every post carries at least one as a quotable anchor.

---

## Hook (line 1)

**Required.** A position, a number, or a tension. No context run-up.

**Hook anti-patterns (forbidden):**
- Question headlines with no immediate answer.
- "What most people don't know…" and variants.
- "I'm excited to announce…"
- A list in line 1.
- Emojis as an attention crutch.

**Strong:** A concrete number tied to your buyer's reality.
**Weak:** "Today I want to talk about [topic]."

---

## Structure

```
1. Hook          → 1 line. Number, position, or tension.
2. Intro         → 2-3 short paragraphs. The concrete friction the hook names.
3. Background    → Context, brief. Real moments, not abstract strategy.
4. Thesis        → 1 sentence. Quotable. Fed by the Always-Use pool.
5. Arguments     → 2-4. Pain-Pop-Proof each. One argument per block.
6. Outro         → Close the loop back to the intro. Persona-specific call.
```

**Argument pattern: Pain-Pop-Proof**

- **Pain.** A concrete pain in the persona's language (a `personas.md` quote is fair game).
- **Pop.** The position — what holds instead.
- **Proof.** A number, a case study, or a linked source.

---

## Hard rules (in addition to voice-guide.md)

1. **Punctuation and spelling** follow your `voice-guide.md` (e.g. em-dash policy, locale spelling). If voice-guide.md bans em-dashes, use period, colon, or comma.
2. **First person singular** for founder-led content. **First person plural** for company content.
3. **No second-person imperative ("You should…")** in the thought-leadership body. Imperative only in the final call.
4. **Source frequency.** Every factual claim gets one source. For a 200-600 word post, 1-3 sources is enough. No pseudo-academic "a source every 150 words."
5. **Prefer sources your buyer trusts** (local/industry over generic vendor logos, if your personas signal that).
6. **Customer anonymization** per `voice-guide.md`. Only named customers with explicit permission.
7. **Max 3 hashtags**, at the end, never in the body.
8. **No "PS:" inserts** as fake intimacy. If the point matters, it belongs in an argument block.

---

## Outro call (persona-specific)

The call hangs off the hook. One clear next step, no engagement-begging.

Map each call to the persona and their stage (build from `positioning.md` business model + `personas.md`):

| Persona | Stage | Default call |
|---|---|---|
| [Persona A] | [stage] | [specific, low-friction next step] |
| [Persona B] | [stage] | [specific, low-friction next step] |
| [Persona C] | [stage] | [specific, low-friction next step] |

**Forbidden as outro:**
- "What are your thoughts? Comment below."
- "Share this post if you…"
- "Follow me for more…"
- Generic "reach out" with no path.

---

## Quality gate (check before publishing)

- [ ] Persona explicitly named.
- [ ] Hook in line 1, no run-up, no anti-pattern.
- [ ] Thesis carries at least one Always-Use phrase (not necessarily verbatim).
- [ ] Every argument follows Pain-Pop-Proof.
- [ ] Every factual claim has a source, inline or linked.
- [ ] Punctuation/spelling per voice-guide.md.
- [ ] No banned terms (check against voice-guide.md § Banned terms).
- [ ] No hedging without a real reason.
- [ ] Sentence length per voice-guide.md, with deliberate rhythm contrast.
- [ ] Customer anonymization checked.
- [ ] Outro call matches the chosen persona and stage.
- [ ] Max 3 hashtags. No "PS:". No "What are your thoughts?".

---

## Non-goals

What this file is **not**:
- Not a hashtag-strategy guide.
- Not an algorithm-hack manifest. Optimize for buyers, not the feed.
- Not a replacement for `voice-guide.md`. Its channel application.
