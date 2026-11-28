---
name: stop-slop
description: Remove AI writing patterns from prose while preserving the author's voice and technical precision. Use when drafting, editing, auditing text for AI tells, or capturing new slop patterns to improve the skill.
metadata:
  trigger: Drafting prose, editing drafts, auditing text for AI patterns, evolving anti-slop rules
  author: redsilence (https://t.me/rdsimmune)
---

# Stop Slop

Eliminate predictable AI writing patterns from prose without flattening the author's voice or stripping real meaning.

## Workflow (Algorithm)

Run these four steps in order:

1. **Read context first.** Identify the format (essay, docs, email, post), audience, language, and register. Protect domain terms, factual nuance, and the writer's natural voice. Never turn nuanced prose into robotic one-liners.
2. **Detect tells.** Scan against [references/phrases.md](references/phrases.md) and [references/structures.md](references/structures.md). Separate **hard bans** (throat-clearing, formulaic binary contrasts, em-dash crutches, vague declaratives) from **context calls** (meaningful adverbs, technical passive voice, genuine questions).
3. **Rewrite cleanly.** Cut announcements and scaffolding, name the human actor where someone decided or acted, vary sentence length naturally, and state claims directly.
4. **Score and gate.** Rate 1–10 on each dimension below. Revise if total < 35/50 or any single dimension < 6.

## Modes

- **Rewrite (default):** Return clean prose directly. Skip commentary unless asked.
- **Audit:** List offending lines, the rule violated, and a minimal fix without rewriting the whole piece.
- **Evolve:** When the user flags a missed AI tell or a false positive, propose the smallest update to `references/` (plus an exception if needed) so the skill improves over time.

## Core Rules

1. **Cut filler and empty modifiers.** Remove throat-clearing openers, emphasis crutches, and filler intensifiers (`really`, `just`, `literally`, `fundamentally`). Keep adverbs that carry concrete scope, time, or precision (`only`, `previously`, `approximately`). See [references/phrases.md](references/phrases.md).
2. **Break formulaic structures.** Cut binary contrasts ("not X, it's Y"), negative listings, dramatic fragmentation, rhetorical setups, and false agency. See [references/structures.md](references/structures.md).
3. **Prefer active human subjects.** Name who acted or decided. Do not hide responsibility behind passive voice or inanimate verbs ("the decision emerged"). Keep passive voice only when the actor is unknown or irrelevant (e.g., system logs).
4. **Be concrete.** Replace vague declaratives ("The reasons are structural") and lazy extremes (`always`, `never`, `everyone`) with the specific fact, number, or constraint.
5. **Put the reader in the scene.** Drop narrator-from-a-distance commentary ("People tend to...", "Nobody designed this"). Address the reader or name the actors directly.
6. **Vary rhythm naturally.** Mix short and medium sentences. Break compulsive three-item lists. Vary paragraph endings. No em-dashes.
7. **Trust readers.** State facts without softening, hand-holding, or pull-quote aphorisms.

## Quick Checks

Before delivering prose:

- Throat-clearing opener ("Here's what/why/the thing", "It turns out")? Cut it.
- Empty intensifiers or hedges (`deeply`, `truly`, `simply`, `genuinely`)? Cut them.
- Passive voice or inanimate subject hiding an actor? Name the person or team.
- Pseudo-cleft Wh- opener ("What makes this hard is...", "Why this matters is...")? Lead with the subject.
- "Not X, it's Y" contrast or negative listing? State Y directly.
- Compulsive three-item rhythm or three consecutive same-length sentences? Break the pattern.
- Em-dash anywhere? Replace with a comma, colon, or period.
- Vague claim without evidence ("The implications are significant")? Name the implication.
- Meta-commentary ("In this section, we'll...", "Think about it")? Delete it.
- Did the rewrite lose technical accuracy or turn into generic LinkedIn-style punchlines? Restore the nuance.

## Scoring

Rate 1–10 on each dimension:

| Dimension | Question |
|-----------|----------|
| Directness | Statements or announcements? |
| Rhythm | Varied naturally, not metronomic or choppy? |
| Trust | Respects reader intelligence without hand-holding? |
| Authenticity | Sounds like a real person in this domain? |
| Density | Anything cuttable left? |

Revise if total < 35/50 or any dimension < 6.

## Evolving This Skill

Keep rule updates disciplined so the skill sharpens instead of bloating:

1. **Verify recurrence.** Only add a pattern seen repeatedly across outputs, not a one-off stylistic quirk.
2. **Pick one home.** Put phrases in [references/phrases.md](references/phrases.md), syntax patterns in [references/structures.md](references/structures.md), and before/after pairs in [references/examples.md](references/examples.md).
3. **Include the fix and boundary.** Every new rule needs a plain replacement and, where relevant, when *not* to apply it.
4. **Log changes.** Record rule updates in [CHANGELOG.md](CHANGELOG.md).

## Examples

See [references/examples.md](references/examples.md) for before/after transformations.

## License

MIT
