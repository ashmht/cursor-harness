# Critical PR Review — Extended Axes & Author Feedback

Loaded on demand from `SKILL.md` for Performance/Observability deep checks or when acting on review feedback as the PR author.

## Performance axis (activate on queries, loops, hot paths, caches, unbounded I/O)

- Check for N+1 queries, missing indexes for new access patterns, unbounded result sets or allocations, and blocking I/O on a request or event-loop path.
- Flag only where it plausibly matters; cite the path and scale assumption.

## Observability axis (activate on logs, metrics, traces, alerts, dashboards, new async/money/failure paths)

- **Coverage:** a broad rescue that reports success with no signal is a finding.
- **Safety:** structured logging rather than raw stderr/ad-hoc logger; no secrets/PII in logs, spans, or metric labels (privacy details stay on Security).
- **Cardinality:** metric labels from small fixed sets — no user/tenant/raw URL/error-text labels, no unbounded attribute maps on hot paths.
- **Actionability:** new alerts have a real signal and consistent warn/critical; heavy dashboard SQL is materialized, not inline in a panel.
- Boot placement of instrumentation belongs on the Boot/load-order check; "who's watching the deploy" stays on Rollout.

## Acting on feedback as the author

Feedback is a claim to verify, not an order to follow.

1. Read every item before changing anything. Ask about unclear items first — items are often related.
2. Verify each claim against the code with the same bar as Section 4: one reachable path, callers, and any existing guard.
3. For "implement this properly" suggestions, search for real usage first. Unused code gets a deletion proposal, not a fuller implementation.
4. If feedback conflicts with a decision the user already made, stop and ask the user.
5. Push back with the trace, test, or caller proving the feedback wrong. If your pushback turns out wrong, state what you checked and fix it.
6. Fix blocking items (breakage, security) first, then simple ones, then complex ones. Test each fix on its own.
7. When replying in the review thread, answer the concern first. Say what changed and where, or why no change was needed. Cite the check that settles it and flag any remaining uncertainty. Skip the investigation log.
