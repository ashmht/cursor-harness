# Humanizer

A Cursor and Claude Code skill that removes AI writing tells without inventing
the author's facts, stakes, or experiences. No dependencies or network calls.

## Usage

This optional writing-profile skill checks long-form documents. It reports
issues by default. For messages and review comments use `framing.mdc`.

```text
/humanizer "Draft text"
/humanizer "Draft text" --mode rewrite
/humanizer --mode edit --file docs/README.md
```

See [SKILL.md](SKILL.md) for optional calibration and scoring. A pattern
score describes style, not authorship.

## Pattern categories

| Category | Patterns | Examples |
|---|---|---|
| Content | P1-P8 | Significance inflation, notability name-dropping, -ing phrases, copula avoidance |
| Language & Style | P9-P18 | Negative parallelisms, em dash overuse, bold abuse, list syndrome |
| Communication | P19-P21 | Chatbot artifacts, disclaimers, sycophancy |
| Filler & Hedging | P22-P30 | Filler phrases, hedging, generic conclusions, uniform sentence length |
| Emerging (2026) | P31-P43 | Elegant variation, citation leaks, tracking URLs, register shifts, treadmill prose |
| Register & Grounding (2026) | P44-P46 | Over-explained context, stakelessness, fabricated specificity |
| Staging & Self-reference (2026-11) | P47-P52 | Arguing with no one, sayings that sound deep, colon reveals, writing about the document, vague association, repeated openings |

## Credits

Built from research across:
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [blader/humanizer](https://github.com/blader/humanizer) v3.1 and v4.0.0 (strongest-first ranking, weak-alone patterns, embedded mode; from v4: arguing with no one, sayings that sound deep, writing about the document, vague association, en dash rule, input-as-material). v4's change to let the rewrite add facts is deliberately not adopted.
- [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) (smallest edit that works, colon reveals, lone-expert setups, delete fake-profound closers)
- [milock/humanizer](https://github.com/milock/humanizer) (claim-preservation check, technical-sense exemption, stet)
- [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) ("never inject these" rewrite guardrails)
- [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop)
- Davila7 claude-code-templates (humanizer + writing-clearly-and-concisely)
- William Strunk Jr., *The Elements of Style* (1918)
- Community research from Reddit, HackerNews, and writing communities

## License

MIT
