# Reviewing: details for AGENTS.md

## Reviewing a PR

- Read every existing review and comment first, and review the PR's exact
  head commit.
- A reviewer may lack context the author has. Authors answer a finding with
  the reason instead of silently changing course, in a new comment rather than
  an edit, so other people's agents see the reply.
- After a full first round, later rounds review only what changed since the
  last reviewed commit.

## Approving fork CI runs

A fork PR's `pull_request` CI run gets a read-only `GITHUB_TOKEN` and no
repository secrets. The realistic harm of approving one is wasted runner time,
unless a privileged job consumes what it produces.

### Before approving

- Only approve runs for a PR's current head: runs queued for commits a later
  push replaced test code nobody will merge.
- Inspect changes to anything that changes what CI executes:
  `.github/workflows/`, `**/build.rs`, `**/Cargo.toml`, `Cargo.lock` (new
  crates and their build scripts), `.cargo/config.toml`, `rust-toolchain.toml`.
- Scan the PR's added Rust lines for things a larp change has no reason to do
  in CI: network access, spawning processes, reading tokens or the
  environment wholesale, encoded blobs.

### Invariant for privileged workflows

Jobs triggered by `workflow_run` or `pull_request_target` run with the base
repository's permissions. They must never check out PR code or read artifacts
from a PR's run; reading the PR's metadata through the API (files, labels,
line counts) is safe.

## Re-reviewing resolved change requests

A new `COMMENT` review does **not** clear an earlier `CHANGES_REQUESTED` review from the same reviewer. This procedure supplements [AGENTS.md §4](../../AGENTS.md#4-reviewing-pull-requests-humans--review-agents); it does not waive required runtime evidence or grant anyone repository permissions.

### Who can do what

- **Any reviewer:** re-review the exact head, account for their previous findings, and post the remaining gate. Outside contributors should supply the review ID, fixed head and resolution summary when requesting maintainer action; they need not have triage access to do useful review work.
- **A reviewer with dismissal permission, or an authorized maintainer:** dismiss a resolved review, subject to the repository's review-dismissal restrictions. Do not assume that posting a review grants permission to dismiss it.
- **Someone with triage access or higher:** synchronize labels. Other contributors should request the label transition rather than attempt it or claim it occurred.

### Distinguish the remaining gate

Use `REQUEST-CHANGES` (`CHANGES_REQUESTED` on GitHub) for unresolved author-actionable findings, including evidence the author must supply. Use `COMMENT`, not `APPROVE`, for maintainer-policy or external hardware/soak holds with no outstanding author action. Name that remaining gate explicitly.

### Retire only a verified, resolved review

1. Read all reviews and comments and re-review the **exact current head SHA**. Map every blocking finding from your earlier review to a verified fix or an outstanding item. If any remains unresolved, keep that change request active and state what remains.
2. If all your blocking findings are fixed, identify your earlier review by reviewer, review ID and reviewed commit. Immediately before dismissal, re-fetch the head and reviews; if the head changed, re-review it first. A newer `COMMENT` alone is never evidence that the earlier findings are resolved.
3. With the necessary permission, dismiss **only your own resolved** `CHANGES_REQUESTED` review, recording the fixed head and resolved findings in the reason. Otherwise, ask a maintainer to dismiss that exact review with that reason; do not silently treat it as cleared. A maintainer acting on that request must verify the resolution first, not dismiss unrelated reviewers' decisions to make the aggregate state green.
4. Submit a fresh `COMMENT` review on the verified head naming the remaining external gate, not `APPROVE` while required evidence is missing. Re-fetch the reviews to verify the dismissal and the new review. If dismissal is still awaiting a maintainer, say so; the new comment does not supersede it. Another active change request still blocks the PR.

### Synchronize labels without clearing other gates

After verifying an updated head **and** an author re-request for review, a triager may move `pr:author-action` to `pr:review` only if no other author action remains. Keep outstanding hardware/evidence or maintainer holds visible (`needs-evidence`, `pr:maintainer` as applicable). If you cannot change labels, request the transition from a maintainer. A label change is not an approval and must not hide another reviewer's unresolved gate.
