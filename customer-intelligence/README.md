# Customer Intelligence

## Building Your Content Foundation from Conversations

The customer intelligence layer turns raw conversations — sales calls, customer interviews, and internal positioning sessions — into structured insights that feed every downstream motion: content, outbound, positioning, and the messaging canvas.

## Where to drop what

Three input folders, by conversation type. Any format works (Fathom, Gong, Granola, Otter, plain notes).

| Folder | What goes here | Feeds |
|---|---|---|
| `transcripts/` | Sales call recordings (discovery, demo, follow-up) | `/extract-insights` → strategy + briefs |
| `interviews/` | Customer / win-loss / jobs-to-be-done interviews | `/extract-insights` → strategy + briefs |
| `internal-sessions/` | Internal positioning / strategy meetings where you talk through your own story | `/build-messaging` → the messaging canvas |

Name files descriptively:

```
transcripts/2026-04-15-acme-corp-discovery.md
interviews/2026-04-18-customer-jtbd-headofcs.md
internal-sessions/2026-04-20-positioning-workshop.md
```

## Workflow

### 1. Drop the conversation

Pick the folder that matches the conversation type (table above).

### 1b. (Optional) Fill the messaging canvas from a session

If you recorded an internal positioning session, drop it in `internal-sessions/` and run `/build-messaging`. The skill reads the transcript and drafts answers to each canvas file's questions straight from what you said — no blank pages.

### 2. Run Extraction

Run `/extract-insights` to process new transcripts. The skill reads each transcript and produces structured JSON output capturing:

- Pain points and challenges (verbatim language)
- Buying triggers and timing signals
- Objections raised and how they were handled
- Competitive mentions and comparisons
- Feature requests and use case descriptions
- Emotional language and urgency indicators

### 3. Insights Accumulate

Extracted insights land in `insights/` as structured JSON files, one per transcript. Over time, this directory becomes your richest source of customer voice data.

```
insights/2026-04-15-acme-corp-discovery.json
insights/2026-04-18-globex-demo-followup.json
```

### 4. Pattern Recognition

The real value compounds. Systematic analysis across all calls surfaces patterns that no single conversation reveals:

- Which pain points appear in 80% of discovery calls
- What language buyers actually use (vs. what marketing assumes)
- Which objections repeat and which are edge cases
- How different personas describe the same problem differently

These patterns flow upstream to refine your ICP definition, sharpen persona profiles, and calibrate positioning in the strategy layer.

## Reference

- **`transcripts/`** — Sales call recordings.
- **`interviews/`** — Customer / win-loss / JTBD interviews.
- **`internal-sessions/`** — Internal positioning sessions that feed `/build-messaging`.
- **`insights/`** — Structured extractions accumulate here over time.
