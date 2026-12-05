# ADR 0020: Group releasable changes on integration branches

- Status: Proposed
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
  `pull_request_target`. That event runs in the context of the pull request's base branch,
  so a pull request whose base is not `main` cannot receive the AI review without widening
  where the credential is readable.
- semantic-release reads only the squash commit on `main`. Release intent, including every
  `BREAKING CHANGE` explanation, must be in that one commit.

## Decision

A repository groups pull requests on an integration branch when they must ship in one
release, or when one can only be validated together with another. A change that stands alone
still goes straight to `main`.

An integration branch:

- starts from `main` and is named like any topic branch, `<type>/<description>`, where the
  type is the most significant of the changes it will carry, so the branch lint does not
  change;
- receives its pull requests, each with a Conventional Commit title, through squash merges;
- takes later changes from `main` by merging `main` into it, never by rewriting its published
  history;
- reaches `main` through one pull request, squash-merged as usual. Its title carries the
  release type of the whole set, with `!` when any change is breaking, and its body carries
  every `BREAKING CHANGE` explanation and a `Closes` line for every issue the set closes,
  since merging into a branch other than `main` closes none;
- is deleted once merged, so it never becomes a long-lived development branch.

CI runs on pull requests to any base, so each pull request into an integration branch is
validated before it merges. CI needs no secret, so this widens nothing. The AI review stays
limited to pull requests targeting `main`: it reviews the whole integration branch once, in
its pull request to `main`, and its findings block that merge as they block any other.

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

### A distinct `integration/<description>` branch name

A dedicated prefix would make integration branches recognizable and easy to target in
workflow filters and rulesets. It was not selected because it needs a change to the branch
lint of `@mikode13/git-hooks`, and running CI on every base removes the need for a filter.
It stays available if integration branches need protection rules of their own.

## Consequences

### Positive

- Work that spans several pull requests ships as one release and one version change.
- Changes that must be validated together are measured together before reaching `main`.
- Every pull request is still small, titled and validated by CI.
- The release workflow, the credential boundary and the branch lint stay as they are.

### Negative

- The AI review sees the grouped changes only once, as one larger diff, after they were
  merged into the integration branch.
- The author of the final pull request must gather every breaking explanation and every
  issue to close; a missing one is lost from the release notes or leaves an issue open.
- Merges from `main` into a long-running integration branch add conflicts and merge commits,
  which the final squash removes from `main`.
- CI runs on pull requests to every base, including ones that did not need it.

## Related standards

- [Git workflow standard](../standards/git-workflow.md), to be updated once this decision is
  accepted.
- [Continuous integration standard](../standards/continuous-integration.md), whose rule on
  running CI for pull requests to the default branch extends to every base.
- [Automated pull request review standard](../standards/automated-pull-request-review.md),
  unchanged.

## References

- [GitHub: Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
