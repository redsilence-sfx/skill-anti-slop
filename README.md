# Stop Slop

A skill for removing AI tells from prose.

<img width="3840" height="2160" alt="G-Yg4RVbIAAhVxW" src="https://github.com/user-attachments/assets/902afc15-1f40-4a9d-af24-8cd67afb8ebf" />

## What this is

AI writing has patterns. Predictable phrases, structures, rhythms. This skill teaches Claude (or any LLM) to catch and remove them.

## Skill Structure

```
stop-slop/
├── SKILL.md              # Core instructions
├── references/
│   ├── phrases.md        # Phrases to remove
│   ├── structures.md     # Structural patterns to avoid
│   └── examples.md       # Before/after transformations
├── README.md
└── LICENSE
```

## Quick start

**Claude Code:** Add this folder as a skill.

**Claude Projects:** Upload `SKILL.md` and reference files to project knowledge.

**Custom instructions:** Copy core rules from `SKILL.md`.

**API calls:** Include `SKILL.md` in your system prompt. Reference files load on demand.

## What it catches

**Banned phrases** - Throat-clearing openers, emphasis crutches, business jargon, empty intensifiers/filler adverbs, vague declaratives, meta-commentary. See `references/phrases.md`.

**Structural clichés** - Binary contrasts, negative listings, dramatic fragmentation, rhetorical setups, false agency, narrator-from-a-distance voice, evasive passive voice. See `references/structures.md`.

**Sentence-level rules** - No pseudo-cleft Wh- openers, no em dashes, no staccato fragmentation, no lazy extremes, active human subjects where someone acted, while preserving factual nuance and domain voice.

## Modes & Evolution

- **Rewrite (default)** - Clean prose directly.
- **Audit** - Line-by-line diagnosis with rule references and minimal fixes.
- **Evolve** - Structured loop to log newly spotted AI tells or false-positive exceptions into `references/` so the skill sharpens over time.

## Scoring

Rate 1-10 on each dimension:

| Dimension | Question |
|-----------|----------|
| Directness | Statements or announcements? |
| Rhythm | Varied naturally, not metronomic or choppy? |
| Trust | Respects reader intelligence without hand-holding? |
| Authenticity | Sounds like a real person in this domain? |
| Density | Anything cuttable left? |

Revise if total < 35/50 or any dimension < 6.

## Author

[redsilence](https://t.me/rdsimmune)

## License

MIT. Use freely, share widely.
