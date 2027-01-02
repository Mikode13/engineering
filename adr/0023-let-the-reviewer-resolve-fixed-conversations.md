# ADR 0023: Let the reviewer resolve fixed conversations

- Status: Accepted
- Date: 2027-01-01
- Domains: Shared, Delivery
- Applies to: MiKode repositories hosted on GitHub

## Context

The automated review required by
[ADR 0017](0017-use-ai-as-a-required-pull-request-reviewer.md) opens a conversation for each
finding, and every open conversation holds the merge. A later review rechecks each finding and
answers in its conversation when it looks fixed. Until now only a person could resolve it. That
was a precaution while nobody knew how good those answers were.

On 2027-01-01 the 366 conversations of the reviewer in 79 pull requests of five repositories were
examined; see
[learning 33](../learnings/automated-pull-request-review.md#33-a-looks-fixed-answer-is-reliable).
The reviewer had answered 304 with "Looks fixed". No later review contradicted one of them, and
each of 24 chosen at random matched the change in the files. In practice, a person was closing by
hand what the reviewer had already decided correctly.

Two limits appeared:

- **Some answers rest on what a person wrote.** In a few cases the evidence was the pull request
  description or an issue, such as a description that says the maintainer confirmed a rule. The
  reviewer can read that statement but cannot know that it is true.
- **GitHub asks for more permission than the action needs.** Resolving a conversation with a
  workflow token fails with `pull-requests: write` alone and works once `contents: write` is
  added. That permission can also write to the repository.

## Decision

**The reviewer's implementation resolves the conversation of a finding that a later review
confirms as fixed in the files of the pull request.**

- **Only from a complete review.** The result is valid and is not `incomplete`. Silence about a
  finding is never a fix, and neither is a fix of only part of it.
- **Only when the files show it.** When the decision rests on the pull request description, an
  issue or a reply, the reviewer says so and the conversation waits for a person.
- **Whatever the severity.** The evidence is the same for a `SUGGESTION` and for a `BLOCKER`, and
  a `BLOCKER` holds the merge through the outcome of the review, not only its conversation.
- **Never in silence.** The conversation keeps an answer that names the commit and what removed
  the defect, and the review summary lists what was resolved this way.
- **It is undone when it was wrong.** When a later review finds the defect again, the
  implementation reopens the conversation that it resolved.
- **Only its own conversations.** It never resolves one that a person or another tool opened.

The permission to write lives in a separate job that only resolves and reopens conversations. That
job has no provider credential, checks out and runs nothing from the pull request, and checks for
itself that each conversation it receives is the reviewer's and belongs to the reviewed pull
request.

A repository adopts this when it moves its pins to a reviewer revision that implements it, and adds
the job to its caller in the same pull request.

## Alternatives considered

### Keep a person resolving every conversation

It needs no permission, and somebody looks at each fix. In the conversations examined that look
changed no outcome, and its cost grows with every finding.

### Resolve only suggestions

A suggestion does less harm if the reviewer is wrong. The evidence did not show that the answer
about a `SHOULD FIX` is less reliable, and those conversations are the ones that take longest to
check by hand.

### Resolve every finding reported as fixed

This needs no distinction in the review contract. It would let a sentence in the description, which
the author of the change controls, close a finding.

### Add the permission to the job that publishes the review

It saves a job. That job handles the reviewer's complete output, which the content of a pull request
can influence, so it would keep write access to the repository next to the largest untrusted input.

### Use a dedicated GitHub App

An App token was reported to need the same `contents: write`. It adds a private key to store and
rotate without reducing what the token can do.

## Consequences

### Positive

- A fixed finding stops holding the merge without anyone's intervention.
- The open conversations of a pull request are the ones that need a person.
- A wrong decision is corrected by the next review instead of staying hidden.

### Negative

- A wrong "fixed" can release the merge without a person having read that conversation. The final
  human review and the list in the summary are what is left to notice it.
- A person may never see a suggestion that an agent fixed by itself.
- One job in every repository holds a token that can write to its contents. The default branch's
  ruleset still requires a pull request, but that token could write to other branches, tags and
  releases.
- GitHub does not document the permission, so it can change without notice.
- Every repository's caller needs the new job.

## Related standards

- [Automated pull request review standard](../standards/automated-pull-request-review.md)

## References

All consulted on 2027-01-01. They are reports of users, not documentation of GitHub.

- [GitHub community discussion 204269](https://github.com/orgs/community/discussions/204269):
  combinations of permissions tried with a workflow token.
- [internetarchive/openlibrary#14543](https://github.com/internetarchive/openlibrary/pull/14543):
  the same failure, solved with a separate job.
- [github/gh-aw#35726](https://github.com/github/gh-aw/issues/35726): the same failure with a
  GitHub App token.
