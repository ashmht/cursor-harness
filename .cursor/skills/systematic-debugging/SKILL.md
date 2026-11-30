---
name: systematic-debugging
description: Load FIRST (before any domain skill) whenever something is wrong and you are about to investigate or fix it — a test/CI/build failure, flake, unexpected code or data behavior, a previous fix that did not stick, error spike, stack trace, red CI, wrong query number, "why is this failing", "root cause", "debug", "investigate", "what's broken", "still failing", "regression", or stop-guessing.
---

# Systematic Debugging

No fix until the root cause is known. A fix without an explanation is a guess, and guesses compound.

```text
- [ ] 1. Root cause: read, reproduce, name tree, check changes, trace back
- [ ] 2. Pattern: diff broken path against working sibling code
- [ ] 3. Hypothesis: one written sentence, one minimal variable test
- [ ] 4. Fix: failing test first, one change, verify & prove test catches bug
```

Do not start a phase until the previous one finishes. Set aside any proposed fix until Phase 1 is done.

## Phases

1. **Root cause:** Read the full error/stack/warnings; reproduce with exact command/seed; confirm branch, HEAD, and bound checkout/container (`git rev-parse --abbrev-ref HEAD`, `git status`); check `git diff`/`git log -p`/`git log -S` and env/config deltas; instrument component boundaries and trace backward to the source (`path:line`).
2. **Pattern:** Diff against a working sibling in the same repo; list every difference (config, flags, shape, ordering, timing).
3. **Hypothesis:** State `"I think X is the root cause because Y"` and test one variable at a time. Refuted -> revert and re-hypothesize; never stack guesses.
4. **Fix:** Write a failing test first, apply one root-cause fix (no bundled refactors), verify tests + original reproduction pass, and prove the test fails without the fix. For multi-component tracing or external/flaky timing causes, read `references/phases-and-examples.md`.

## Three strikes

After **3 failed fixes**, stop guessing — the mental model or design is wrong. Return to Phase 1. If no root cause is confirmed or redesign is needed, log a `Blocker:` in `.agent-progress.md` and ask the user before a fourth attempt. Never retry the same approach (longer sleep, extra special case).

## Stop signals (return to Phase 1)

`"Quick fix for now, investigate later"` · `"Let me just try changing X"` · multiple edits before testing · skipping tests to check manually · `"It's probably X"` without evidence · adapting a skimmed pattern · listing fixes before tracing data flow · user asks `"is that actually happening?"` or `"stop guessing"`.

## Report

```markdown
**Root cause:** <one sentence> (`path:line`)
**Evidence:** <log, query, diff, or test output>
**Fix:** <single change and why it fixes the cause>
**Verified by:** <test + reproduction command and output>
**Not verified:** <anything unconfirmed>
```
