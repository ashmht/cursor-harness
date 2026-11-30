# Humanizer — Modes, Return Formats & Scoring

Loaded on demand from `SKILL.md` for `--mode detect`, `--mode edit`, `--score`, or detailed return-format examples.

## Return formats

Write everything to the author in plain editor sentences — no report headers, no `Patterns found: N`, no `Offending text / Why / Fix` triples, no severity labels, no verdict banners.

### Rewrite

Return the rewritten text first. Then, only if useful, 1–3 sentences noting what the author might not notice or might disagree with (a cut sentence, softened claim, removed structure). Do not list mechanical fixes like removed em dashes.

If a substantive gap remains, end with at most 3 one-line questions answerable from memory:

> I left out the claim about scaling because nothing in the draft says what breaks. What does the alert catch, and roughly how late were those discrepancies found before?

If nothing needed changing, return the text unchanged and say so in one sentence.

When another skill or loop invokes humanizer to finalize a PR body, document, or message, return only the final text, any open questions, and one line naming each number, id, or caveat you cut so the caller can restore it.

### Detect

Open with a one-sentence verdict on how the text reads. Walk through the giveaway passages strongest first as a short paragraph or brief list: quote the passage, explain in plain words with pattern numbers in parentheses, and say what to do. Group everything one sentence trips into one item:

> Reads as AI-written, almost entirely because of the opening and the closer. "Reconciliation isn't just a back-office chore — it's the backbone of trust" is a not-X-but-Y line with an em dash and nothing underneath it (P9, P13, P1); cut it and open on the review-time number. "The result?" and "That's the real win." are filler around the one real fact (P41, P24). "Faster, safer, and more transparent" is a triad with evidence for only the first word (P10).

Stop at what changes the author's next edit. Mention weak-alone hits only when they cluster. If clean, say so in one sentence.

### Edit

Read the whole current file before editing (in chunks if long), re-read after editing, then tell the author in 1–3 sentences what changed and anything deliberately left alone, plus any open questions. State any sections skipped.

## Scoring (`--score` only)

Lower is more human:

`score = 4 × patterns_hit + 25 × (1 - burstiness_normalized) + 15 × vocabulary_blacklist_ratio`

Count every distinct pattern hit (including isolated weak-alone hits) for comparability. Clamp to 0–100 and report as a whole number prefixed "about" in one sentence after the verdict naming the main drivers and burstiness read (e.g. `"Score: about 44/100, mostly the opener and the closer; sentence rhythm is fairly varied."`).

Bands: `<20` human on mechanical tells; `20–40` mostly human; `40–60` mixed; `>60` AI-written.

### Substance gate

Before calling any score under 40 "human", require:
1. An owned claim the author would defend.
2. At least one real author-supplied number, name, example, or dated fact.
3. Context or stakes that pass the only-this-author test.

If any fail, say so plainly (e.g. `"Nothing reads as AI anymore, but there's also nothing in it yet that only you could have written."`) and ask the questions that would fill it.
