# Lenny's Panel

A Claude Code skill that runs a **structured panel debate** against your document — PRD, strategy memo, pricing proposal, launch plan, whatever — simulating how real product thinkers from [Lenny's Newsletter](https://www.lennysnewsletter.com) and podcast would react.

- **344 real guests** from the archive (April Dunford, Shreyas Doshi, Sarah Tavel, Jason Cohen, Marty Cagan, and many more)
- **5 debate modes** (Product Review, Academic Debate, Exec Review, Dinner Party, Roast)
- **5 heat levels** (Measured → Scorching)
- **Panelists grounded** in real frameworks, positions, contrarian views, and quotes
- **100% local** — runs inside Claude Code with no API calls, no network, no keys

## What it looks like

```
🎙️  Lenny's Panel — Document Stress-Test

What should the panel review?
  > specs/pricing-v2.md

── Conversation Type ──────────────────────────
  1. Product Team Review       Practical, trade-offs focused
  2. Academic Debate           Structured thesis-antithesis-synthesis
  3. Executive / Board Review  High-level, strategic, risk-focused
  4. Dinner Party              Loose, tangential, storytelling
  5. The Roast                 Adversarial stress-test
Pick [default: 1]: 5

── Heat Level ────────────────────────────────
  1. 🧊 Measured    4. 🌶️ Heated
  2. 🌤️ Warm        5. 🌋 Scorching
  3. 🔥 Direct
Pick [default: 3]: 4

── Proposed Panel ─────────────────────────────────
  1. April Dunford — Positioning & sales pitch expert
  2. Kyle Poyar — Pricing & packaging specialist
  3. Lenny Rachitsky — Newsletter author, former Airbnb growth PM
  4. Hila Qu — PLG & growth advisor
──────────────────────────────────────────────────
Want to swap anyone? [Enter to continue]:
```

Output lands as Markdown (terminal or file), ~1,500–2,500 words of panel discussion with a structured closer (Decision Summary, Board Memo, or Damage Report, depending on mode).

## What documents work well

**Great fits:**
- PRDs, specs, feature briefs
- Strategy memos, positioning docs, GTM plans
- Pricing proposals, packaging docs
- Launch plans, org-design memos
- Roadmap rationale, prioritization docs
- Anything making a strategic claim longer than ~200 words

**Poor fits:**
- Code, pure technical specs with no strategic framing
- Raw data, dashboards, metrics exports
- Anything under 200 words
- Confidential material you wouldn't paste into a prompt

## Install

### User-level (available in every project)

```bash
git clone https://github.com/geldred/lennys-panel.git ~/.claude/skills/lennys-panel
```

### Project-level (one repo only)

```bash
git clone https://github.com/geldred/lennys-panel.git .claude/skills/lennys-panel
```

That's it. No dependencies, no API keys, nothing to build.

## Use

Inside Claude Code, type:

```
/lennys-panel
```

Or just ask Claude naturally: *"Run Lenny's panel on this PRD"*, *"Stress-test this memo with Lenny's guests"*, *"Get the roast treatment on this pricing doc."*

Claude walks you through document input, mode, heat level, and panel selection — then generates the debate.

## How the grounding works (no API, no vectors)

The skill ships with five static JSON files under `data/`:

| File | Size | Purpose |
|---|---|---|
| `guest_index.json` | 156KB | Slim index of all 344 guests — name, roles, expertise, episode count. Fast panel shortlist. |
| `guest_profiles.json` | 6.2MB | Full per-guest profile — frameworks (with descriptions + evidence quotes), contrarian views, key positions, growth/leadership/company-building insights. |
| `chunks.jsonl` | 13MB | 15,669 grep-able chunks across 8 types (framework, contrarian, strategy, takeaway, leadership, growth, company_building, design). |
| `topic_index.json` | 2.6MB | Inverted topic → guests index. Thousands of topics. |
| `disagreements.json` | 2.5MB | **4,367 pre-computed pairs of guests who hold opposing views** on specific topics. The debate fuel. |
| `synthesis.json` | 72KB | Cross-corpus themes, framework inventories, most-recommended resources, key quotes. |

Claude uses ripgrep against these files to find panelists and their real positions at runtime. No embedding model, no API call, no network.

## How it differs from the full pipeline

This skill is a portable extract of a larger project — [Lenny's Archive Analyzer](https://github.com/geldred/lennys-archive-analyzer) — which uses Claude (Sonnet + Opus, via the Batch API) and Voyage AI embeddings for:

- Per-episode structured analysis (Claude Sonnet)
- Cross-corpus theme synthesis (Claude Opus)
- Semantic vector search over 15,669 chunks (Voyage AI)
- Query-specific chunk retrieval

The Python debate tool in that project uses embedding-based semantic search to pull the exact most-relevant chunks for *your specific question*. This skill trades that query-specific vector retrieval for static-index retrieval — faster to install, zero dependencies, ~70–90% of the grounding richness for the debate use case specifically.

**What this skill has that the Python tool doesn't use:** the pre-computed disagreements map (4,367 pairs), the topic inverted index, and the cross-corpus synthesis. Those are actually *better* primitives for panel selection than vector similarity.

**What the Python tool has that this skill doesn't:** semantic chunk retrieval per query. If your doc uses conceptual language that doesn't appear literally in the archive, the Python tool will still find matches; this skill won't.

## Limitations / honest notes

- Panelists simulate positions from their documented profiles. They don't have access to episodes they appeared in after the archive was last built. Treat as high-quality simulation, not direct citation.
- Every framework attributed to a guest comes from their actual profile. No fabrication — but also no new material beyond what's in the static archive.
- 4,367 pre-mapped disagreements cover a lot of territory but not everything. On niche topics you may get a panel with less dramatic tension.
- The skill cannot currently fetch *new* episode content. Rebuild the `data/` directory from [Lenny's Archive Analyzer](https://github.com/geldred/lennys-archive-analyzer) to refresh.

## License

The skill (code, SKILL.md, README) is free to use, modify, and share for personal and non-commercial purposes.

The archive data under `data/` is derivative of [Lenny's Newsletter](https://www.lennysnewsletter.com) content, which is © Lenny Rachitsky and governed by [the source archive's license](https://github.com/LennysNewsletter/lennys-newsletterpodcastdata-all/blob/main/LICENSE.md). Derivative works like structured summaries are explicitly permitted for non-commercial use; anything you do with this skill must honor those terms.

## Credits

Built on top of [Lenny's Archive Analyzer](https://github.com/geldred/lennys-archive-analyzer). The source material is Lenny Rachitsky's interviews and newsletters — the richness of this skill is entirely downstream of the richness of his archive.
