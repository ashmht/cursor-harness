---
name: pr-critical-thinking
description: Use at the start of an important pull-request task, and again before it is marked ready for review, a human reviewer is requested, or it is merged, including PRs the agent wrote itself. Skip on low-risk PRs (confirm with the user when unsure). Also use when the user says "make me think", "quiz me before I ship", "what did you decide for me", or "what didn't the checks prove". Not for a full line-by-line code walkthrough or reviewing someone else's PR (critical-pr-review).
---

# PR Critical Thinking

The agent did the work; the user owns the result. This skill produces questions the user answers, not answers they read. Handing them the answers is a violation.

## 1. Tier first

- **Skip (low-risk):** docs, `CODEOWNERS`, dev tooling, tests-only, small low-risk UI/config/copy/cleanup tweaks with no money, ledger, settlement, auth/security, migrations, deletion, or live-path concurrency/retries. Confirm in one line if borderline (`"Looks low-risk — skip PR thinking and blind review passes?"`); once confirmed, skip sections 2–5 and blind review passes (no log entry).
- **Full:** production code touching money, ledger, settlement, auth/security, migrations, deletion, retries/concurrency, a live-path default, core pipeline config, or substantial multi-file changes (>150 changed lines).
- **Light (optional downgrade):** when the user asks for a lighter pass on a non-skipped PR (items 1, 6, 7 only, 1 quiz question).

State the tier and reason; log downgrades on non-skipped PRs.

## 2. Hypothesis, before reading code

For non-skipped PRs, ask in one short message before reading code or running commands:
- **Hypothesis:** what do you think the cause or change is?
- **Verified means:** what output convinces you it's done (test, query, metric, screenshot)?
- **Out of scope:** what this PR won't touch.

Log their words verbatim (never suggest or reconstruct answers; `"Skip"` -> `hypothesis: skipped`; already coded -> `hypothesis: none (asked late)`).

## 3. The card, before ready-for-review

Run after build and `critical-pr-review`. Keep the PR **draft** until Section 4 finishes. Read `references/card-and-log.md` for item details and the log template. Post in chat (<400 words Full, riskiest first):
1. **Evidence before summary** (exact commands, exit codes, output lines; claims without a command = **not run**).
2. **What each green check proved, and what it didn't.**
3. **Decisions I made for you** (Full: >=3 picked vs alternative + why).
4. **What would make this wrong** (2–3 falsifiers + whether each ran).
5. **Strongest case against shipping** (from fresh-context review).
6. **Quiz** (Full: 3, Light: 1 — anchored to risky `path:line`, no answers or hints).
7. **Your turn** (hypothesis vs reality, one unchecked thing, would you defend to maintainer?).

## 4. Grade honestly & log

Probe vague answers once; `"lgtm"`/`"ship it"`/silence are not passes. Quote their answers verbatim, then show actual code behavior and mark **pass** or **gap** (fix code/PR bugs exposed by gaps before ready). Mark ready only when all pass or they accept a named gap. If they say `"skip, ship it"`, comply once, log `surrendered`, and stop arguing. Optionally log to `.memory-bank/pr-thinking-log.md` (`references/card-and-log.md`).

## Stop signals

Never write `"tests pass"` without command + output; never put quiz answers/hints in the card or PR body; never invent a hypothesis for the user; never mark ready just because CI is green; never silently skip a small risky PR touching money/auth/migrations/deletion/defaults.
