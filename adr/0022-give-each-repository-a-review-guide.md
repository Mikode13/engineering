# ADR 0022: Give each repository a review guide

- Status: Accepted
- Date: 2026-12-31
- Domains: Shared, Delivery
- Applies to: MiKode repositories hosted on GitHub

## Context

The automated review required by
[ADR 0017](0017-use-ai-as-a-required-pull-request-reviewer.md) runs in every repository with
the same instructions. It does not know what a repository's documents hold, when a change
needs one of them, or what matters most in a review there.

`Mikode13/.github#43` lets the reviewer read any file of the repository from a folder. It
reads three documents whole in every review: `docs/architecture.md`, `docs/decisions.md` and
`README.md`. That list is the same for every repository, which has two costs:

- **Reading too much.** On 2026-12-30 the decision log of `Mikode13/harness` was 455,725 bytes,
  about 170,000 tokens. Every review reads it, even of a change that touches no decision. The
  review's context limit is 400,000 tokens.
- **Missing something.** The reviewer is not told about a document outside the list, such as
  `docs/learnings.md`.

The shared instructions also state as true of every repository something that is particular to
one: that known defects in `src/` are deliberate teaching material, to be marked pre-existing. In
another repository that can keep a new defect from holding the merge.

[ADR 0019](0019-use-progressive-context-and-shared-skill-routing.md) gives an agent only the
context its task needs, and keeps conditional navigation in `AGENTS.md`. It does not say where
guidance for one kind of task goes. `AGENTS.md` is loaded for every task, so guidance only a
review needs makes it longer and less coherent for all the others.

## Decision

Every MiKode repository the automated review runs on owns a `REVIEW.md` at its root. It tells a
reviewer what is particular to reviewing that repository. `Mikode13/engineering` provides the
[template](../templates/REVIEW.template.md), and each repository completes its own copy.

### What it holds

- **What to check first:** the parts of the repository where a mistake does most harm, and what
  to look for in them.
- **Documents:** what each one holds and when a review reads it. A document is read whole when
  its condition is met. `docs/architecture.md` is always read, because
  [ADR 0018](0018-require-project-owned-architecture-documentation.md) makes it the starting
  context of a review.
- **Deliberate choices:** what a reviewer could take for a defect and is not, with a link to the
  decision that explains it. The section is removed when there is none.

It does not repeat what has another owner. Instructions for any agent stay in `AGENTS.md`, which
the reviewer still receives. Severities, outcomes and publication stay in the
[review standard](../standards/automated-pull-request-review.md).

### How it is applied

- **It is trusted, so it comes from a trusted revision,** never from the pull request under
  review. A change to `REVIEW.md` is reviewed like any other and applies once merged.
- **It guides and does not waive.** It cannot lower a severity, exclude files from the review,
  accept a risk or change an outcome. A deliberate choice explains the existing code; it does not
  excuse a new defect.
- **What it asks to read is checked.** The review states which documents the change needed. One
  that was needed and not read whole makes the review `incomplete`.
- **It serves every review.** The MiKode review skill uses it in a local review as well as in the
  automated one.

### Adoption

A repository adopts this all at once, when it moves its pinned reviewer to a revision that
requires the file. From that revision on, a missing `REVIEW.md` is missing required context and
makes the review `incomplete`. No revision only warns about it.

The pull request that moves the pins also adds the completed `REVIEW.md`. It is reviewed by the
revision it replaces, because the caller runs from the default branch, and the next review finds
both in place. A repository that adds the reviewer for the first time does the same.

## Alternatives considered

### Put the guidance in AGENTS.md

`AGENTS.md` already owns conditional navigation, and the reviewer already receives it, so this
needs no new file. Every other task would load it too, and the file would mix what an agent does
in the repository with how its changes are judged.

### Keep one list of documents for every repository

This is what `Mikode13/.github#43` does. It needs nothing from each repository, but it reads large
documents that a change does not need and misses those outside the list.

### Let the reviewer decide what to read

The reviewer could find the documents by itself. Nothing would then say which ones a change
needed, so a review that missed an important one would still count as complete.

### Warn about a missing file while repositories adopt it

A period in which a missing file is only reported lets a repository move its pins first and
write the guide later. Nothing would make it finish. The pin already lets each repository choose
when it adopts, so the period adds a state to maintain and no freedom.

### Make the file optional

A small repository has little to say in it. An optional file leaves its absence ambiguous: nobody
could tell a repository with nothing to add from one that forgot. A short file states it.

## Consequences

### Positive

- A review reads a large document only when the change needs it.
- The reviewer knows what matters in each repository, and the shared instructions describe none
  in particular.
- `AGENTS.md` stays about working in the repository.
- A maintainer can adjust the reviews of one repository without changing the reviewer.

### Negative

- Every repository has another required file to write and keep current.
- A condition that is wrong or too narrow makes the reviewer skip a document it needed. The check
  finds a document that was needed and not read, not one the reviewer judged unnecessary.
- A repository can weaken its own reviews with a poor guide. Its changes go through a review, but
  that review follows the previous version.
- A repository cannot move to a later reviewer, even for an unrelated fix, without writing its
  guide.
- The reviewer and the review skill have to change before any repository can adopt it.

## Related standards

- [Automated pull request review standard](../standards/automated-pull-request-review.md)
- [Documentation standard](../standards/documentation.md)
- [Agent context and skill routing standard](../standards/agent-context-and-skill-routing.md)

## References

- [Claude Code: Code Review](https://code.claude.com/docs/en/code-review), consulted on
  2026-12-31. It also adjusts what it flags with a `REVIEW.md` in the repository, read from the
  base or default branch and never from the pull request's own changes.
- Implementation: `Mikode13/.github#45`
