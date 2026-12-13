# Pending review on another person's pull request

A pending review is a draft on GitHub. Only the user who made it can see it,
and nobody is notified until they press Submit. That makes it the right
hand-off: the agent writes and anchors the comments, and the user reads,
edits and submits.

## Comment shape

Write one finding per comment. Start with the consequence for the reader
or system. For a subtle bug, walk through one example in order: what has
already happened, where the failure occurs and what the next caller does.

Let the diff show the line under review. Cite the decisive `path:line` for
evidence elsewhere. Keep exact names and numbers that help the author verify
the issue. Leave the rest of the investigation in the local record.

Recommend the smallest sound fix. If order matters, say what needs to happen
first and why. Use a `suggestion` block when the change fits the anchor.

Use `Blocking:`, `Nit:` or `Question:` for those findings. A concern gets
no prefix. Aim for under 90 words of prose. Cut incidental detail before
cutting a step that explains the bug. Use GitHub Markdown and sentence case. A
finding you could not confirm is a question ("Does `retry!` reach this when
the lock is held?"), not a claim. Before posting a policy, intent, or ownership question, check team channels and recent threads first and cite any decision you find instead of asking.

The finding contract labels (`Severity:`, `Behavior:`, `Impact:`,
`Evidence:`, `Refutation attempted:`, `Suggested direction:`) stay in the
local report. Include the refutation only when the author needs it ("`call`
rescues `Timeout`, but not `Faraday::ConnectionFailed`").

A good one:

```markdown
Blocking: External collaborators see an empty report even when they have items.
The controller lets them in (`reports_controller.rb:191`), but this query
only includes the default team.

Include their items as `report_query.rb:598-606` does when
`!visible_team.everyone?`. Test that a collaborator can see their own items.
```

Read it once as the author. Can you tell what breaks, when, and what to
change without opening every reference? Avoid em and en dashes in prose.

## Review body

One to three sentences: the verdict and main reason ("I'd wait to merge
because retries can send duplicate emails."), then any finding that cannot anchor to a diff
line, with a permalink at the head SHA
(`https://github.com/<owner>/<repo>/blob/<sha>/<path>#L<n>`). Don't repeat
the inline comments and don't add headers.

## What to post

- Every blocking finding and every concern that survived section 5.
- At most three nits. Fold the rest into one body sentence or drop them.
- Nothing an existing thread already says. When an open thread covers the
  same finding and you have new evidence, put that evidence in the review
  body and name the thread.

## Input file

```json
{
  "head_sha": "<the head SHA you reviewed>",
  "body": "Two blocking issues, both in the retry path; the rest are nits.",
  "comments": [
    {"path": "app/x.rb", "line": 42, "severity": "blocking", "body": "Blocking: ..."},
    {"path": "app/x.rb", "start_line": 50, "line": 54, "severity": "concern", "body": "..."},
    {"path": "app/y.rb", "line": 7, "side": "LEFT", "severity": "nit", "body": "Nit: ..."}
  ]
}
```

`line` is the file line on that side of the diff: `RIGHT` (default) for
added and context lines, `LEFT` for removed ones. A multi-line comment adds
`start_line` in the same hunk. `severity` is `blocking`, `concern`, `nit` or
`question`.

## Posting

```bash
S=~/.cursor/skills/critical-pr-review/scripts/post_pending_review.py
python3 "$S" --pr <n> --input /tmp/review-<n>.json --dry-run
python3 "$S" --pr <n> --input /tmp/review-<n>.json
```

The script refuses to post when the head moved since `head_sha`, a comment
is not on a diff line, a body breaks the shape above, or the PR is the
user's own. It never sends an `event`, so the review stays pending, and it
reads the review back to confirm `PENDING` and the comment count. If you
already have a pending review on the PR, it stops and names it; `--append`
adds the new threads to that review and leaves its existing comments and
body alone.
