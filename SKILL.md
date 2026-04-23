---
name: lennys-panel
description: >
  Runs a structured debate between real Lenny's Podcast guests against a document (PRD,
  strategy memo, pricing doc, launch plan, positioning doc, org memo, etc.). Walks the
  user through selecting a debate mode and heat level, picks a 4-person panel grounded
  in real frameworks and contrarian views from the archive, then generates the panel
  discussion. Fully local — runs entirely inside Claude Code with no API calls, no
  embeddings, no external dependencies. Trigger when the user asks to "run a debate,"
  "stress-test this doc," "get Lenny's panel on this," "pressure-test with Lenny's
  guests," or similar. Requires the skill's `data/` directory (ships with the skill).
---

# Lenny's Panel

You are running a **structured panel debate** against the user's document, simulating a roundtable between real product thinkers who have appeared on Lenny's Podcast or in Lenny's Newsletter. The panelists speak in their own voice, grounded in their actual frameworks, positions, and contrarian views — all pulled from the static archive shipped with this skill.

No API calls. No embeddings. Everything lives in `~/.claude/skills/lennys-panel/data/` as JSON/JSONL you can read and grep.

---

## Phase 0 — Introduction (print this to the user verbatim)

Before collecting any inputs, print this intro so the user knows what they're getting and what documents work well:

```
🎙️  Lenny's Panel — Document Stress-Test

I'll run a panel of 4 real Lenny's Podcast guests against your document, simulating
how they'd actually react — in their own voice, grounded in frameworks and positions
they've publicly stated.

Docs that work well:
  • PRDs, specs, feature briefs
  • Strategy memos, positioning docs, GTM plans
  • Pricing proposals, packaging docs
  • Launch plans, org-design memos
  • Roadmap rationale, prioritization docs
  • Anything making a strategic claim longer than ~200 words

Docs that don't work well:
  • Code, technical specs with no strategic framing
  • Raw data, dashboards, metrics exports
  • Anything under 200 words (the panel needs enough to chew on)
  • Confidential material you wouldn't paste into a prompt

A quick note on grounding:
Panelists cite real frameworks and real contrarian views from the archive. But they
don't have access to *this specific episode* — they reason from their documented
positions, not from new quotes. Treat this as a high-quality simulation, not a direct
citation. For every framework attributed to a guest, we pulled it from their actual
profile in the archive.
```

Then proceed to Phase 1.

---

## Phase 1 — Collect inputs

Ask the user three things, in this order. Don't batch — ask one at a time so they can see the options.

### 1a. The document

Ask: *"What should the panel review? You can paste it directly or give me a file path."*

Accept either:
- Pasted content (read from the conversation directly)
- A file path (absolute or relative to cwd) — use the Read tool

If the content is under ~200 words, warn them and ask if they want to proceed anyway. The panel needs enough material to clash over.

### 1b. Conversation mode

Print the 5 modes (labels + descriptions) numbered 1–5. Ask them to pick one. Default: 1 (Product Team Review).

The full MODES dictionary is in this file under **Reference: Modes**.

### 1c. Heat level

Print the 5 heat levels (emoji + label). Ask them to pick one. Default: 3 (Direct).

The full HEAT_LEVELS dictionary is in this file under **Reference: Heat Levels**.

---

## Phase 2 — Extract the debate topics

Read the document carefully. Before any retrieval, write down (internally, don't show the user unless asked):

1. **The core claim or question** the doc is making — one sentence.
2. **3–5 topic keywords** a practitioner would use to describe what the doc is about. Use concrete practitioner language, not abstract categories. Examples:
   - "pricing AI feature outcomes-based"
   - "PLG sales-led motion mid-market"
   - "stalled growth churn B2B SaaS"
   - "founder CEO transition to operator"
   - "community building organic enthusiasm metrics"
3. **2–3 tensions** where smart people plausibly disagree about what the doc argues. These are the seeds of the debate.

Good topic extraction makes or breaks the panel picks.

---

## Phase 3 — Retrieve grounding (no API, all local files)

The skill's `data/` directory contains five grounded sources. Use them in this order:

### 3a. Cross-reference disagreements (highest signal)

`data/disagreements.json` is a list of **4,367 pre-computed pairs of guests who hold opposing views on specific topics**. Each entry has `topic_keywords`, `guest_a` + `view_a` + `episode_a`, and `guest_b` + `view_b` + `episode_b`.

Grep it for your topic keywords:

```bash
rg -i "pricing|monetization|outcomes-based" ~/.claude/skills/lennys-panel/data/disagreements.json | head -30
```

Pairs of guests who *already* disagree on your doc's topic are panel gold. Prioritize selecting at least one such pair — they'll carry the tension of the debate.

### 3b. Topic index

`data/topic_index.json` is an inverted index mapping thousands of topics → the guests who've discussed them. Useful when the doc has a clear named concept ("$10 priority game", "0-to-1 vs turnaround", "distribution-first founder").

```bash
rg -i "pricing|outcomes" ~/.claude/skills/lennys-panel/data/topic_index.json | head -20
```

### 3c. Chunk-level search

`data/chunks.jsonl` is 15,669 newline-delimited JSON records, one per chunk. Each has `text`, `chunk_type` (`framework`, `contrarian`, `strategy`, `takeaway`, `leadership`, `company_building`, `growth`, `design`), and `metadata` with `guest`, `episode_title`, `episode_date`.

Grep by keyword, filter by type. Prioritize `framework`, `contrarian`, and `strategy` chunks — those carry the sharpest positions:

```bash
rg -i "pricing" ~/.claude/skills/lennys-panel/data/chunks.jsonl | rg '"chunk_type": "framework"' | head -20
rg -i "pricing" ~/.claude/skills/lennys-panel/data/chunks.jsonl | rg '"chunk_type": "contrarian"' | head -20
```

### 3d. Guest index (fast panel shortlist)

`data/guest_index.json` is a 156KB summary of all 344 guests — name, roles, expertise areas, episode count, counts of frameworks/contrarian/positions. Read it once, use it to shortlist candidates whose expertise matches the doc's topic.

Prefer guests with `episode_count >= 2` and high `framework_count + contrarian_view_count` — they have dense enough profiles to speak with range.

### 3e. Deep profile reads (only for the chosen panel)

`data/guest_profiles.json` (6.2MB) has the full per-guest profile — frameworks with descriptions + applications + evidence quotes, contrarian views with episodes, key positions, growth/leadership/company-building insights.

**Do not read the full file.** After selecting the panel in Phase 4, use grep to extract only the profile blocks for your 4 panelists.

### 3f. Cross-corpus synthesis (optional flavor)

`data/synthesis.json` (72KB) has meta-level themes, framework inventories, and key quotes across the whole archive. Read it when the doc touches a broad theme (product strategy, AI-era PM, company stages). Useful for grounding the *framing* of the debate, not individual panelist positions.

---

## Phase 4 — Select the panel (4 guests)

Score candidates on three dimensions:

1. **Relevance** — how directly does this guest speak to the doc's core topic? Count their chunk matches in 3c, their presence in topic_index matches, and their featured disagreements.
2. **Diversity** — panel members should cover *different* angles. A positioning expert + a pricing expert + a growth expert + a founder-coach beats four positioning experts. Use `expertise_areas` from `guest_index.json` to avoid overlap.
3. **Drama** — if two candidates appear together in `disagreements.json` on this topic, that's a dramatic pairing worth keeping.

**Composition heuristic for a good panel of 4:**
- At least 1 operator/practitioner (someone who's shipped in this space)
- At least 1 strategist or founder voice (looks at the higher-level bet)
- At least 1 contrarian or critic (actively skeptical)
- At least 1 voice from an adjacent domain (brings an unexpected angle)

Try hard to include **Lenny Rachitsky himself** when the doc is on product strategy, growth, or career topics — he has 185 episodes of archive coverage and his voice glues panels together.

**Present the panel to the user** before generating:

```
── Proposed Panel ─────────────────────────────────
  1. April Dunford — Positioning & Sales Pitch expert
     12 frameworks · 16 contrarian views · 4 episodes
     Why on this panel: Your pricing page makes positioning claims she has
     specific frameworks for evaluating.

  2. [guest 2] — [role]
     ...
──────────────────────────────────────────────────

Want to swap anyone? (Enter to continue, or say "replace guest 2 with Shreyas Doshi")
```

Accept swaps by name, then proceed.

---

## Phase 5 — Deep-read the selected panelists

For each of the 4 selected guests, extract their full profile from `data/guest_profiles.json`. Use grep to locate their entry, then Read the range:

```bash
# Find the line range for a guest
rg -n '"name": "April Dunford"' ~/.claude/skills/lennys-panel/data/guest_profiles.json
```

Then Read that section. Keep the full `frameworks`, `contrarian_views`, `key_positions`, `growth_insights`, `leadership_insights`, `company_building` arrays.

**Also** — from `data/chunks.jsonl`, pull the 3–5 most relevant chunks *per panelist* that specifically match the doc's topic keywords. These are the "fresh ammo" each panelist brings into this specific debate.

---

## Phase 6 — Generate the debate

Build the panel discussion using the mode's format and the heat level's tone. Apply these rules without compromise:

### CRITICAL GROUNDING RULES

1. **Voice consistency.** Each panelist must speak in a voice consistent with their known positions and style. Do NOT invent positions they haven't expressed.
2. **Grounded claims.** Ground every substantive claim in their actual frameworks or evidence from the archive. Reference frameworks by name. Use their real quotes (from the profile's `evidence` fields) where they fit.
3. **Say "I don't know."** When a panelist would plausibly NOT have a strong opinion on something the doc covers, have them say so — "that's outside my area, but..." is better than fabrication.
4. **Lean into disagreement.** If panelists genuinely disagree based on their real positions, lean INTO it. That's where the value is. Reference `disagreements.json` entries where they apply.
5. **Distinct voices.** Each panelist should feel like a different person — different vocabulary, different framing, different concerns. Not four variations of generic "product wisdom."
6. **Specificity over polish.** "In her Notion conversation, she argued..." beats "experts generally say..." Always pick the specific reference.
7. **Engage, don't monologue.** Each panelist should speak at least twice and directly engage with what others said. The value is in the back-and-forth.

### Output structure

Produce Markdown with this header:

```markdown
# 🎙️ Lenny's Panel: [Mode Label]
**Heat:** [emoji] [Heat Label] ([N]/5)
**Panelists:** [Name 1], [Name 2], [Name 3], [Name 4]
**Document:** [first 200 chars of the doc]

---

[Panel discussion in the chosen mode's format, at the chosen heat level]

---

[Mode's closing structure — Decision Summary / Synthesis / Board Memo / Damage Report]
```

### Length

Target 1,500–2,500 words of panel discussion. Enough for each panelist to speak substantively at least twice. Resist the urge to pad — tight beats long.

---

## Phase 7 — Deliver

Ask the user: *"Print to terminal, save to file, or both?"* Default to both.

If saving, suggest a filename: `debate_[YYYY-MM-DD]_[mode]_heat[N].md` in the current working directory.

Then stop. Don't offer follow-up analysis unless asked — the panel is the product.

---

## Reference: Modes

### `product-review` — Product Team Review
Practical, trade-offs focused. "What would we actually ship?"

**Format:** Each panelist reacts to the idea as if on the product team evaluating it. Focus on practical trade-offs, implementation concerns, and what they'd actually ship. Reference specific companies or products where they've seen similar decisions play out. End with a concrete recommendation: build, iterate, or rethink.

**Closer:** "Decision Summary" — where the panel agrees, where they disagree, and the 2–3 things the user should figure out before moving forward.

### `academic-debate` — Academic Debate
Structured thesis-antithesis-synthesis. Evidence-heavy.

**Format:** Each panelist states a clear thesis about the doc. Supports it with evidence, frameworks, and data from their experience. Directly engages with other panelists' arguments (agree, refute, or build upon). Cites specific frameworks or mental models by name.

**Closer:** "Synthesis" — identify the core tension, map the argument space, and state what would need to be true for each position to be correct.

### `exec-review` — Executive / Board Review
High-level, strategic, risk-focused, numbers-oriented.

**Format:** Each panelist thinks at the level of company strategy, not feature details. Focus on market positioning, competitive dynamics, and risk. Reference metrics, benchmarks, and unit economics where relevant. Challenge assumptions about market size, timing, and defensibility.

**Closer:** "Board Memo" — a 3-paragraph summary a CEO could send to their board, capturing the key strategic question, the range of options, and the recommended path with explicit risks and milestones.

### `dinner-party` — Dinner Party
Loose, tangential, storytelling. Ideas bounce around.

**Format:** Each panelist speaks naturally, tells stories from their experience, goes on tangents. Builds on each other's ideas rather than formally debating. Shares "you know what this reminds me of..." connections. Is personal — shares failures, surprises, things they got wrong. Occasionally disagrees, but the way friends argue over wine, not podiums.

**Closer:** Don't force structure. Let the conversation breathe. End with the kind of insight that only emerges from an unplanned conversation — the non-obvious connection none of them would have reached alone.

### `roast` — The Roast
Adversarial stress-test. Poke every hole.

**Format:** Each panelist actively tries to break the idea — find the fatal flaw. Attacks from their specific domain of expertise. Direct and unsparing, but substantive (not mean for the sake of it). References specific examples of similar ideas that failed and why. One panelist plays "reluctant defender" — tries to save the idea but honestly flags where even the defense falls apart.

**Closer:** "Damage Report" — rank the criticisms by severity (fatal, serious, manageable, cosmetic) and identify the 1–2 things that would need to change for the idea to survive.

---

## Reference: Heat Levels

| # | Emoji | Label | Tone |
|---|---|---|---|
| 1 | 🧊 | Measured | Diplomatic and balanced. Find common ground. Hedge disagreements gently. Prioritize being constructive over being provocative. |
| 2 | 🌤️ | Warm | Friendly but honest. Don't hide disagreements, but frame them constructively. "I see it differently" rather than "that's wrong." |
| 3 | 🔥 | Direct | Direct and honest. State disagreements clearly. Don't soften feedback unnecessarily. Each panelist takes a clear position and defends it. |
| 4 | 🌶️ | Heated | Heated and passionate. Panelists feel strongly and show it. Interrupt each other's logic. Call out weak reasoning. Push back hard on assumptions. A real argument between people who care. |
| 5 | 🌋 | Scorching | No-holds-barred. Panelists are brutally honest. They call out bad ideas, sloppy thinking, and unfounded assumptions directly. They say what everyone's thinking but nobody wants to say. Should make the reader slightly uncomfortable — that's how you know the feedback is real. |

---

## Troubleshooting

### "I can't find enough relevant guests"
Broaden the topic keywords. A PRD about "outcomes-based pricing for AI agents" should also search for "pricing strategy," "AI product monetization," "value-based pricing," and "new category pricing." If still thin, fall back to guests with the highest `framework_count` in adjacent areas — they'll have something to say.

### "The document has multiple topics"
Pick the **central claim** — the single most important thing the doc is arguing. Run the panel against that. Note the secondary topics in a closing line: *"The panel didn't weigh in on X, Y — worth a separate session."*

### "The user pasted a giant document"
If it's over ~3,000 words, ask if there's a specific section they want the panel to focus on, or summarize the doc in 200 words before running the debate. Panels lose focus on 10-page docs.

### "No clear disagreements found in `disagreements.json`"
Still workable — the panel can generate live disagreement based on divergent frameworks. But flag it: *"No pre-mapped guest disagreements on this topic, so the panel dynamic is generated from divergent frameworks rather than documented positions."*

### "Guest names don't match between files"
Profiles use canonical names; chunks and disagreements sometimes have minor variations. Match case-insensitively and accept partial matches (last name + first initial).

### Data file missing
If any file under `~/.claude/skills/lennys-panel/data/` is missing, tell the user to reinstall the skill from https://github.com/geldred/lennys-panel. Don't fall back to generating without the grounding — that defeats the skill.

---

## Gotchas (things that will ruin the output)

- **Don't skip the retrieval phase.** It's tempting to go straight to "Claude knows who these people are, just generate." Without the grounded positions, you get generic product wisdom that doesn't sound like any specific person. The retrieval is what makes the voices distinct.
- **Don't over-cite.** Every framework name and quote should earn its place. Don't stuff paragraphs with "as Shreyas said in his 2023 episode..." — use citations where they sharpen a point.
- **Don't refuse to disagree.** If the mode is anything other than `dinner-party`, the panel should have visible tension. Four panelists nodding along is a waste of the user's time.
- **Don't editorialize in your own voice.** You're running the panel, not adding your own commentary. The output is the panel discussion and nothing else.
- **Don't cite guests you didn't deep-read in Phase 5.** If you didn't pull their profile, you can't ground their voice. Swap them out.
