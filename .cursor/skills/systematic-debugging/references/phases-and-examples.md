# Systematic Debugging — Phase Details & External Causes

Loaded on demand from `SKILL.md` for complex multi-component tracing, pattern diffing, or timing/external issues.

## Phase 1–2 checklist details

- **Instrument boundaries:** When a path crosses components (CI -> build -> deploy, controller -> service -> worker -> DB, frontend -> API), log what enters and leaves each boundary once, find where data first goes wrong, and investigate only that component.
- **Trace backward:** From the bad value, trace what produced it and who called that until you reach the source. Fix at the source, not where it surfaced.
- **Pattern diff:** Find working sibling code in the same repo (another handler, resource serializer, or passing test), read it completely before adapting, and list every difference — config, env vars, feature flags, data shape, ordering, timing — without dismissing small differences.

## Phase 4 verification details

- Write the simplest failing automated test using the repository's test runner (or a minimal script under `tmp/` if no framework fits). Test real code; mock only what cannot run. Watch it fail for the expected reason.
- Prove the test catches the bug: revert the fix -> fails; restore the fix -> passes.

## Genuinely external causes

If the cause is environmental, timing-dependent, or third-party, state what you checked, add fitting handling (retry, timeout, clear error), and add logging so the next occurrence leaves evidence. Most "no root cause" conclusions are an incomplete Phase 1 — check that first.

For flaky/timing-dependent tests, poll for the expected state with a timeout instead of adding or lengthening a `sleep`.
