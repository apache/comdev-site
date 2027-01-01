---
title: Mentoring a new committer
tags: ["mentoring","committers","non-code"]
---

# Mentoring a new committer

Becoming a committer recognizes the project's trust in a contributor's sustained work and judgment, not only their ability to write code. Apache committers include writers, designers, community organizers, event coordinators, user-support helpers, issue triagers, marketers, and real-world users who bring sustained feedback alongside software developers. See [Non-code contributions](/contributors/non-code.html) for the full range of roles that keep an Apache project healthy.

Because day-to-day conventions vary from one project to another, a mentor can help a new committer get set up for their specific area of work, learn the project's unwritten norms, and grow into a confident steward of the community.

## Help a new committer get set up for their work

Start by making sure the new committer's ASF account and relevant permissions are working, and point them to the [Guide for New Committers](https://infra.apache.org/new-committers-guide.html) for ASF-wide setup details.

Clarify what "write access" means in practice for someone whose primary work is not in the main source code repository. Depending on their focus, committer privileges may apply to editing the project website, documentation repository, or wiki; labeling, triaging, and managing tickets in Jira or GitHub Issues; moderating mailing lists or community channels; or publishing blog posts and event announcements.

Explain the social conventions around making changes in your project rather than assuming they are obvious. Clarify whether the project uses review-then-commit or commit-then-review for code, documentation, and website updates; how pull requests or proposals are merged; which checks are expected to pass; and how [decision-making and lazy consensus](/committers/decisionMaking.html) apply to community and documentation decisions as well as code. If any of these conventions are undocumented, encourage the new committer to note the gaps while their onboarding experience is still fresh.

## Help non-code committers get started

Non-code committers sometimes hesitate to use unfamiliar developer tools or feel unsure where their authority begins. A few concrete steps as a mentor make the transition much smoother:

* Pair with them on their first website edit, documentation pull request, wiki update, issue-triage session, or community announcement so unfamiliar tooling (such as Git, Markdown, or Jira) does not become an unnecessary barrier.
* Help make their role and ongoing work visible on `dev@` and in project channels, for example by pointing contributors to their documentation, design, event, or community threads.
* Reinforce that high-signal non-code work carries full weight in project discussions, including grounded bug reproductions and API feedback from real downstream deployments, documentation structure, UX and design feedback, and user support.

## Model clear changes, reviews, and attribution

Committers do not only publish their own work; they also review and merge changes from others across code, documentation, website pages, blog posts, and design proposals. Walk through what your project expects in a clear commit message or review note: a concise summary of what changed, enough context to explain why, references to related issues or mailing list discussions, and proper attribution for external contributors (such as `Co-authored-by` trailers when squashing or amending).

Invite them to co-review a few pull requests, documentation edits, or community proposals with you. Highlight how to give direct, respectful feedback that helps contributors improve their work without taking it over from them.

## Encourage other contributors

Committership is about sustaining the project community, not only merging changes. Because new committers remember what was hard to find or understand as a contributor, they are often especially effective at welcoming newcomers across every discipline.

Encourage them to triage incoming issues, answer questions on the mailing list or chat channels, review first-time documentation or code pull requests, help with events or outreach, and guide beginners through their [first patch](/mentoring/firstpatch.html) or first [non-code contribution](/contributors/non-code.html). Over time, you can also help them take on broader mentoring responsibilities using the [mentoring mentors](/mentoring/mentor.html) guide.

## Explain the path to the PMC

In projects where committership and PMC membership are separate roles, new committers often wonder how the PMC works and whether non-code contributors can join. Explain that PMC oversight depends on broad judgment and community stewardship, not only coding.

Encourage them to participate in public `dev@` discussions, share non-binding feedback on governance and release votes, and help verify releases from their area of expertise, such as reviewing release notes, documentation, onboarding instructions, and user experience alongside build checks. Point them to [Becoming a PMC member](/committers/becomingapmcmember.html) for a broader overview of what PMCs look for.

## Examples from ASF projects

Projects across the ASF document non-code and beyond-PR-count paths to committership in different ways. Sharing concrete examples can help new committers and PMCs alike see how this works in practice:

* [Apache Beam: Become a Beam Committer](https://beam.apache.org/contribute/become-a-committer/) explicitly notes that you do not have to be a code contributor to become a committer, highlighting documentation, user support, community outreach, events, and project management.
* [Apache Airflow: Committers and PMC members](https://github.com/apache/airflow/blob/main/COMMITTERS.rst) states that contributors can become committers and PMC members without changing a line of code, based on sustained community participation and visibility.
* [Apache OpenDAL: Becoming a Committer](https://opendal.apache.org/community/committers/becoming-a-committer) emphasizes sustained trust and real-world impact over pull request volume, including concrete issue reports from production workloads, design discussions, user support, and deployment case studies.

## Further reading

* [Non-code contributions](/contributors/non-code.html)
* [Guide for New Committers](https://infra.apache.org/new-committers-guide.html)
* [Committer resources](/committers/)
* [Decision making](/committers/decisionMaking.html)
* [Becoming a PMC member](/committers/becomingapmcmember.html)
