---
title: Mentoring a new committer
tags: ["mentoring","committers"]
---

# Mentoring a new committer

Becoming a committer gives a contributor write access and a visible role in the project, but the day-to-day conventions vary from one Apache project to another. As a mentor, you can help a new committer get set up, learn the project's unwritten norms, and grow into a confident steward of the community.

## Walk through setup and repository conventions

Start by making sure the new committer's ASF account, repository access, and GitHub linking are working, and point them to the [Guide for New Committers](https://infra.apache.org/new-committers-guide.html) for ASF-wide setup details.

Explain the social conventions around making changes in your project rather than assuming they are obvious. Clarify whether the project uses review-then-commit or commit-then-review, how pull requests are merged, which checks are expected to pass before merging, and how [decision-making and lazy consensus](/committers/decisionMaking.html) work in practice. If any of these conventions are undocumented, encourage the new committer to note the gaps while their onboarding experience is still fresh.

## Model useful commit messages and code reviews

Committers not only push their own changes, they also review and merge pull requests from others. Walk through what your project expects in a clear commit message: a concise summary of what changed, enough context to explain why, references to related issues or mailing list discussions, and proper attribution for external contributors (such as `Co-authored-by` trailers when squashing or amending).

Invite them to co-review a few pull requests with you. Highlight how to give direct, respectful feedback that helps contributors improve their patch without taking the work over from them.

## Encourage other contributors

Committership is about sustaining the project community, not only merging code. Because new committers remember what was hard to find or understand as a contributor, they are often especially effective at welcoming newcomers.

Encourage them to triage incoming issues, answer questions on the mailing list, review first-time pull requests, and guide beginners through their [first patch](/mentoring/firstpatch.html). Over time, you can also help them take on broader mentoring responsibilities using the [mentoring mentors](/mentoring/mentor.html) guide.

## Explain the path to the PMC

In projects where committership and PMC membership are separate roles, new committers often wonder how the PMC works and what it takes to be invited. Explain how your project separates day-to-day technical work from PMC governance, and encourage them to participate in public discussions, verify release candidates, and share non-binding feedback on `dev@` votes.

Point them to [Becoming a PMC member](/committers/becomingapmcmember.html) for a broader overview of what PMCs look for.

## Further reading

* [Guide for New Committers](https://infra.apache.org/new-committers-guide.html)
* [Committer resources](/committers/)
* [Decision making](/committers/decisionMaking.html)
* [Becoming a PMC member](/committers/becomingapmcmember.html)
