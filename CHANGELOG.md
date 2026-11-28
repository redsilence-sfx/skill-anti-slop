# Changelog

## 2026-11-28

### Changed
- **Author attribution (`SKILL.md`, `LICENSE`)**: Updated maintainer/author to `redsilence`.
- **Execution workflow (`SKILL.md`)**: Added a 4-step detection/rewrite/scoring algorithm, Rewrite/Audit/Evolve modes, and per-dimension minimum score gate (`< 6`).
- **Rule calibration (`SKILL.md`, `references/phrases.md`, `references/structures.md`)**: Scoped adverb, passive voice, Wh- opener, and 3-item list rules to catch AI tells without destroying domain accuracy or natural voice.
- **Skill evolution protocol (`SKILL.md`)**: Added a disciplined loop for adding new patterns and exceptions to `references/`.
- **Examples (`references/examples.md`)**: Removed an em-dash contradiction in Example 4 and added Example 6 on preserving technical nuance.

## 2026-01-13

### Added

**Phrases (references/phrases.md)**
- Throat-clearing: "Here's what I find interesting", "Here's the problem though"
- Performative emphasis: "creeps in", "I promise", "They exist, I promise"
- Telling instead of showing: "This is genuinely hard", "This is what leadership actually looks like"

**Structures (references/structures.md)**
- Binary contrasts: "Not X. But Y.", "It's not this. It's that.", "stops being X and starts being Y"
- Rhythm patterns: staccato fragmentation, dashes for dramatic pause, hedging as reassurance
- Word patterns: absolute words (always, never, everyone, etc.), AI-overused intensifiers (deeply, truly, fundamentally, inherently, simply, literally, inevitably)

## 2026-01-12

- Restructured skill following Claude Code best practices (PR #1)
- Split into SKILL.md and references/ folder

## 2025-01-12

- Initial release
