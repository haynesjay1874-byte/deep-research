# Changelog

All notable changes to `deep-research` are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this project loosely tracks SemVer.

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
