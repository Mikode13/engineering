# ADR 0021: Group releasable changes on integration branches

- Status: Accepted
- Date: 2026-12-05
- Domains: Shared, Delivery
- Applies to: MiKode repositories hosted on GitHub that release from `main`

## Context

[ADR 0008](0008-use-conventional-commits-and-squash-merges.md) makes every pull request one
squash commit on `main`, and [ADR 0011](0011-use-semantic-release-for-automated-npm-publication.md)
publishes a release from every releasable commit there. One `feat` or `fix` pull request is
therefore one release, and one breaking pull request is one major version. When a piece of
work spans several pull requests, the version climbs once per pull request, consumers see
intermediate releases nobody meant to ship, and a breaking change split across pull requests
costs several majors.

Some changes also cannot be validated alone. A change measured with the evals of
`@mikode13/harness` may need another unmerged change to be in place for the measurement to
mean anything, so neither can reach `main` first.

Two constraints shape any answer:

- The [AI review](../standards/automated-pull-request-review.md) reads its provider
  credential from an environment limited to the default branch, through
  `pull_request_target`. GitHub takes that workflow from the default branch and evaluates
  environment rules for it against the default branch, whatever the pull request's base, so
  a pull request into another branch can receive the review without widening where the
  credential is readable.
- semantic-release reads only the squash commit on `main`. Release intent, including every
  `BREAKING CHANGE` explanation, must be in that one commit.

## Decision

A repository groups pull requests on an integration branch when they must ship in one
release, or when one can only be validated together with another. A change that stands alone
still goes straight to `main`.

An integration branch:

- starts from `main` and is named `<type>/<description>-integration`, for example
  `feat/uroboros-integration`, where the type is the most significant of the changes it will
  carry. The name is a valid topic branch, so the branch lint of `@mikode13/git-hooks` does not
  change, and its `-integration` suffix lets a ruleset name every integration branch with the
  pattern `*/*-integration`;
- receives its pull requests, each with a Conventional Commit title, through squash merges;
- takes later changes from `main` by merging `main` into it, never by rewriting its published
  history. A maintainer pushes that merge directly: its rulesets give repository and
  organization administrators an `always` bypass, and do not require linear history, since a
  merge commit is what keeps the branch's history intact;
- reaches `main` through one pull request, squash-merged as usual. Its title carries the
  release type of the whole set, with `!` when any change is breaking, and its body carries
  every `BREAKING CHANGE` explanation and a `Closes` line for every issue the set closes,
  since merging into a branch other than `main` closes none;
- is deleted once merged, so it never becomes a long-lived development branch.

CI runs on pull requests to any base, so each pull request into an integration branch is
validated before it merges. CI needs no secret, so this widens nothing.

The AI review runs on every non-draft pull request into an integration branch as well, so
each change is reviewed in its own small diff. Its workflow still runs from the default
branch through `pull_request_target`, so the credential boundary does not change. A ruleset
targeting `*/*-integration` protects integration branches as the default branch is protected:
it requires a pull request, allows only squash merges, blocks force pushes and requires the CI
check and `AI Review / required`, so blocking findings block a merge into an integration
branch too. The pull request to `main` is reviewed again as a whole, and its findings block
that merge as they block any other.

Releases still happen only from `main`. Nothing in the release workflow changes.

## Alternatives considered

### Merge every pull request to `main`

The current practice. It was rejected for grouped work because each pull request releases a
version, and changes that must be validated together cannot be merged one at a time.

### A long-lived development branch

A permanent `develop` branch would batch everything, but it would leave `main` and the
published package behind by default, and every change would pay for a second merge whether
it needed grouping or not. Short-lived branches keep the default path unchanged.

### Prerelease channels

semantic-release can publish prereleases from dedicated branches. That still publishes every
step, adds npm distribution tags and promotion rules, and the
[publication standard](../standards/automated-npm-publication.md) forbids prerelease channels
without a separate decision. It was rejected as more machinery than the problem needs.

### Non-releasing commit types for intermediate steps

Titling intermediate pull requests `chore` or `refactor` would avoid releases, but it
misdescribes the change and loses the release intent semantic-release relies on. It was
rejected.

### Review only the pull request to `main`

The AI review would see the grouped changes once, in the final pull request. It was rejected
because one large diff hides each change's intent, and a file over the review's size limit
leaves the review incomplete; reviewing each pull request into the integration branch keeps
every diff small.

### An `integration/<description>` prefix

A prefix would name integration branches as clearly as the suffix, but `integration` is not a
change type, so the branch lint of `@mikode13/git-hooks` would need an exception. The suffix
gives rulesets the same pattern with no change to the lint. It was rejected.

### Ordinary branch names with no marker

Naming integration branches like any topic branch would need nothing new, but no ruleset could
tell them apart, so whether a blocking finding blocks a merge into one would depend on the
maintainer's discipline. It was rejected.

## Consequences

### Positive

- Work that spans several pull requests ships as one release and one version change.
- Changes that must be validated together are measured together before reaching `main`.
- Every pull request is still small, titled, validated by CI and reviewed by the AI review.
- The release workflow, the credential boundary and the branch lint stay as they are.
- Merges into an integration branch are blocked by the same checks as merges into `main`.

### Negative

- The administrators' bypass that pushes the merge of `main` lets them push anything else to
  an integration branch too, unreviewed; using it only for that merge is the maintainer's
  discipline.

- The AI review runs twice over the same changes: once per pull request into the
  integration branch and once over the whole set in the pull request to `main`.
- Each repository needs one more ruleset, for `*/*-integration`, and a topic branch whose
  description happens to end in `-integration` is protected as an integration branch.
- The author of the final pull request must gather every breaking explanation and every
  issue to close; a missing one is lost from the release notes or leaves an issue open.
- Merges from `main` into a long-running integration branch add conflicts and merge commits,
  which the final squash removes from `main`.
- CI and the AI review run on pull requests to every base, including ones that did not need
  them.

## Related standards

- [Git workflow standard](../standards/git-workflow.md)
- [Continuous integration standard](../standards/continuous-integration.md)
- [Automated pull request review standard](../standards/automated-pull-request-review.md)

## References

- [GitHub: Actions `pull_request_target` and environment branch protections changes](https://github.blog/changelog/2025-11-07-actions-pull_request_target-and-environment-branch-protections-changes/),
  researched on 2026-12-05: since 2025-12-08, environment rules for `pull_request_target`
  evaluate against the default branch.
- [GitHub: Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
