---
title: Adding PMC members
tags: ["pmc","election"]
---

# Adding PMC members

This document describes a typical ASF project's process for handling the
vote to add a new PMC (Project Management Committee) member - when it is
separate from voting to add the person as a committer.

Links to templates mentioned in the process appear [#NewPMCMember-EmailTemplates](later in 
this document). If your PMC automatically adds committers as PMC members, follow the process
for doing both at the same time in the [New 
committer](https://community.apache.org/pmc/adding-committers.html) advice.

The [Contributor Ladder](https://community.apache.org/contributor-ladder.html) helps 
explain different roles.

{{% toc %}}

<span id="NewPMCMember-Summary"></span>
## TL;DR - Inviting a new PMC member

1. The existing PMC members discuss the proposed PMC member.  (Use [this template](/templates/pmc-member-discuss.txt).)
1. If the discussion seems to be going positively, call a vote. (Use
   [this template](/templates/pmc-member-vote.txt).)
1. Close the vote. (Use [this template](/templates/pmc-member-results.txt).)
1. If the result is positive, invite the new PMC member. (Use [this
   template](/templates/pmc-member-invite.txt).)

If they accept, then:

1. If the new PMC member is already is already a committer, and they have an Apache ID, grant them appropriate PMC privileges. Use the 
   [committee roster tool](https://whimsy.apache.org/roster/committee/) (or
   [ppmc roster tool](https://whimsy.apache.org/roster/ppmc/) for
   incubating projects) on Whimsy to update the roster.
1. Announce the new PMC member. (Use [this
   template](/templates/pmc-member-announce.txt).)

<span id="#NewPMCMemberGuidelines"></span>
## Guidelines for inviting a new PMC member

Frequently adding members to your project's PMC helps to ensure the
sustainability and longevity of your project, and brings new ideas into
the discussion.

As a PMC member, you should frequently look at your
project's active committers and contributors (including non-code
participants) and consider whether having their voice in the
decision-making process would better serve your stakeholders, and
contribute to the Foundation's mission of providing software for the
public good.

<span id="NewPMCMember-Discussion"></span>
### Discussion

Any PMC member may propose a potential PMC member.
This is **not** the sole responsibility or right of the PMC chair.

We do the discussion and vote on the `private@` mailing list to enable a frank
discussion. But do keep in mind that if the candidate is elected, they
will be able to inspect the archives, so keep your discussion respectful
and professional.

We invite _people_ to join as PMC members, not GitHub IDs. It is
fine to refer to the candidate's GitHub ID for context, but the person should
be referred to by their name as they refer to themselves in email. It is not necessary to have their full legal
name (that will be kept private). If a person is known only by their GitHub
ID, it is ok to ask them for their real name prior to holding a VOTE.

### Vote

Start a separate [VOTE] thread for each new person. This makes it much easier
to review the email archives.

We need to be sure that they are committed people with whom we can work.
They will be our peers. We will have already observed that they are
committed to the project and graceful toward users and other developers.

Don't wait too long before proposing and don't be too hasty. There is a
trade-off and something about timeliness. A point is reached where it
becomes obvious that we should invite them. This encourages them and keeps
them enthusiastic. If we leave it too long, then we risk them becoming
disillusioned.

Let the Vote thread run for one week.

Follow your PMC's documented rule for electing people, if it has one. Many projects require at least three binding +1 votes and no -1 votes. If there is no documented rule, the [ASF voting process](https://www.apache.org/foundation/voting.html) default for procedural votes (simple majority) applies: more binding +1 votes than -1 votes, and a -1 is not a veto (vetoes apply only to code modifications). Even then, a vote should have at least three binding +1 votes to show PMC support, and any -1 should be discussed and, if possible, resolved before inviting the person.

### Invitation and welcome

After a positive result, record the result on the PMC list with a `[RESULT][VOTE]` subject
and then invite the candidate. We give candidates a chance to decline PMC membership in private.
They can post a reply to the PMC mailing list.

After we reach a decision on the `private@` list, and after the steps above, we
announce the new PMC member on the `dev` list. We can then each follow up with
our praise and welcome messages in public.

Other notes about the process are available on the main [Apache site](https://www.apache.org/dev/pmc.html#newpmcmember).

<span id="NewPMCMember-EmailTemplates"></span>
## Email Templates

* [PMC member vote](/templates/pmc-member-vote.txt)
* [PMC member vote results](/templates/pmc-member-results.txt)
* [PMC member invitation](/templates/pmc-member-invite.txt)
* [PMC member announcmement](/templates/pmc-member-announce.txt)
* [PMC member welcome](/templates/pmc-member-welcome.txt)

