# PR Critical Thinking — Card Item Specs & Log Format

Loaded on demand from `SKILL.md` when composing the Section 3 card or logging to `.memory-bank/pr-thinking-log.md`.

## Section 3 card item details (Full tier < ~400 words; riskiest first; overflow in collapsed list below quiz)

1. **Evidence before summary.** Each command behind a claim with exit code and output lines (`12 examples, 0 failures`, row count, balance). Any claim without a command this session is marked **not run**. No prose summary above this list.
2. **What each green check proved, and what it didn't.** Per check: property established, one plausible bug it would still pass, and whether this session wrote the check from the same assumption as the code.
3. **Decisions I made for you.** Defaults, scope cuts, reinterpreted/conflicting requirements, rejected alternatives, unhandled cases, numbers taken on someone's word. Per item: picked vs alternative and why (Full tier: at least 3, or say what you looked for).
4. **What would make this wrong.** 2–3 falsifiers, each with the check that would expose it and whether it ran; include any diff/PR-body number that doesn't tie to another number in it.
5. **Strongest case against shipping**, taken from the fresh-context review's findings (not re-argued by the authoring session).
6. **Quiz.** Full: 3 questions; Light: 1. Anchor each to a risky `path:line` (transaction boundary, ordering, default, amount/sign, nil path, manual ops step, caller outside diff). Ask the user to apply the change to a case the PR doesn't mention. Never put answers, hints, or "expected answer" in the card or PR body.
7. **Your turn.** (a) Hypothesis vs reality (one line). (b) One thing nothing checked. (c) Would you defend this to the maintainer? Yes/no and why.

Light tier includes items 1, 6, and 7 only (add 2–5 only when real content exists, never to pad).

## Section 5 log format (`.memory-bank/pr-thinking-log.md`, newest first)

```markdown
### <branch> — <PR link | no PR yet>
- Tier: full | light (downgraded: yes/no)
- Hypothesis: "<verbatim>" | skipped | none (asked late)
- Verified means: "<verbatim>"
- Hypothesis vs reality: "<their line>"
- Quiz: <n> pass, <n> gap (<topic>) | surrendered
- Unchecked: "<their words>"
- Would defend: yes/no — "<their reason>"
```

A gap topic seen three times should become a mechanism (a test, linter check, or hook), not another prose reminder.
