# Changelog

All notable changes to `deep-research` are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this project loosely tracks SemVer.

## [1.3.0] — 2026-05-19

Adds the `critic` agent — an adversarial reviewer that traces primary sources, flags secondhand drift, surfaces cross-perspective contradictions, and tags per-finding confidence before lead synthesizes the final report.

### Added
- **New `agents/critic-reviewer.md`** — 8th teammate, quality-gate role, does no original research. Reviews all 7 perspective reports across five axes (source verification, secondhand-drift detection, cross-perspective contradiction, R1/R2 compliance, confidence tagging) and returns a structured Issue Report.
- **`commands/deep.md` Phase 3.4** — new Critic Review Pass between research completion and synthesis. Lead routes high-severity issues back to originating researchers for targeted repair (1–2 WebSearch / WebFetch to fix data, trace primary sources, add URLs). Soft timeout 5 minutes — non-blocking.
- **Per-finding confidence tags in the final report**:
  - `✅` `[High]` — multiple primary sources, no contradictions, well-defined
  - `⚠️` `[Medium]` — single primary source or strong secondary
  - `❓` `[Low]` — only secondary, unverifiable, or contradicted (flagged or omitted)
- **Critic Review Summary section** in the synthesis report — shows how many findings were reviewed, how many were repaired, what remains unverified.

### Changed
- **Phase 2** now launches **8 teammates in a single parallel message** (7 researchers + 1 critic; critic starts idle, waits for review request — saves a separate TaskCreate round-trip).
- **Phase 2.2** task list expanded from 7 to 8 (adds task 8 for critic review).
- **Phase 4 synthesis** explicitly consumes critic's confidence tags, cross-perspective contradictions, and reconciliation suggestions.
- **Phase 6 cleanup** now shuts down 8 teammates instead of 7.
- **README architecture Mermaid** updated to show the critic node and review/repair arrows.
- **Lifecycle named "seven-phase"** instead of "six-phase" (added Phase 3.4 Critic Review Pass; renumbered everything downstream by inserting it).

### Wall-clock impact
- `/deep` total time: ~10–20 min (pre-1.3.0) → ~15–30 min (with critic review + targeted repair). Trade quality for time; worth it for product-strategy decisions.

## [1.2.0] — 2026-05-18

Internationalized all seven researcher agents. First-class English source code, smarter search strategy.

### Changed
- **All 7 `agents/researcher-*.md` rewritten in English** as first-class source language. Claude is still fully bilingual at runtime — see "Output language" below.
- **Output language now follows the user's question.** Ask `/deep` in Chinese → Chinese report; ask in English → English report. Each agent prompt explicitly instructs this.
- **New three-tier search strategy** in every agent (`Default English → Supplement Chinese with explicit triggers → Never use secondhand translations`). Stops Chinese sources from being used as downstream secondhand transcriptions of English originals; routes Claude to the primary source.
- **Added R1 (named-object first definition) and R2 (anti AI-slop) writing rules** to each agent — same rules `commands/deep.md` references at the synthesis phase, now enforced one layer earlier.
- **`commands/deep.md` practice color emoji**: 🔷 → 🩵 (cyan), aligned with the agent frontmatter `color: cyan`.
- **Frontmatter `description` now includes cross-validation pair** (e.g. `pairs with ux and practice`), making the hub-and-spoke topology self-documenting at the agent level.

### Fixed
- README claim that prompts are Chinese-default → no longer true; moved off Known limitations.

## [1.1.0] — 2026-05-18

Documentation overhaul. No runtime behavior changes — same `/deep` command, same seven agents, same outputs.

### Added
- English-default `README.md` with shields badges, Mermaid architecture diagram, hub-and-spoke cross-validation table, and prominent links to the real example reports under `examples/`
- `README.zh-CN.md` Chinese translation with parity to the English version
- `CHANGELOG.md` (this file)
- `.claude-plugin/marketplace.json` so the repo can be added as a Claude Code marketplace via `claude plugin marketplace add Hayes-Zhang/deep-research`
- `plugin.json`: `keywords`, `repository`, `author.url`, and version bumped to `1.1.0`

### Planned
- `critic` agent for adversarial peer review and primary-source verification
- Auto second-round drilling on top-2 high-signal findings
- Perspective pruning (skip irrelevant angles per topic, save tokens)
- First-class English researcher prompts
- Bundled presets for hardware / B2B SaaS / consumer-app verticals

## [1.0.0] — 2026-03-24

Initial public release.

### Added
- `/deep <topic>` command — 7-perspective Agent Team (Product, UX, Tech, Practice, Academic, History, Social) with single-round parallel research and hub-and-spoke cross-validation
- Pre-paired researcher cross-validation matrix to avoid full-mesh broadcast storms
- Triple-format output: standalone HTML (dark/light mode, responsive, printable), Markdown, optional Notion page
- Two real research examples in `examples/`: AI-native notes synthesized report (60+ sources, 14 cross-validations) and CLI interaction paradigm per-perspective reports
