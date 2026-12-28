---
title: Mailing lists
tags: ["communication","mailing-lists","etiquette"]
---

The ASF has a long tradition of using mailing lists as the primary
communication format in projects. This is not merely because we've
always done it that way, but is an intentional decision for the health
and sustainability of our communities.

{{% toc %}}

## Inclusion and transparency

Mailing lists ensure that all members of the community can participate
in discussions and decision-making, regardless of their time zone or availability, whereas
synchronous communication platforms (IRC, Slack, Discord, etc.) benefit
only those who are online, and in the channel, at the time of the 
conversation.

Mailing lists are also [permanently and publicly archived][1],
so that people can understand what was decided, why, and by whom, even years after the fact.

Synchronous communication platforms are great for end-user support when people need an answer quickly, and for helping a colleague with a task they are working on in real-time. It's also good for social interactions, and for quick brainstorming. But if project members make provisional decisions about project policy or technical matters in a chat session or even face to face, they should bring what they came up with back to the mailing list so that the whole community can participate.

This is why we say, at the ASF, **If it didn't happen on the mailing list, it didn't happen.**

## Subscribing to a list

You can read the archives and participate in current discussions either
by subscribing to a list, or by using the [lists.apache.org][1] web
interface directly.

Most projects have `users@project.apache.org` and
`dev@project.apache.org` lists, focused respectively on end-user
questions and development activity.

- **To subscribe** (that is, to receive every message sent to the list via email) send a blank email message to `users-subscribe@PROJECT.apache.org`. Substitute the name of the list (e.g. `dev` instead of `users`) and the specific project you're interested in (e.g. `karaf` instead of `PROJECT`).
- **To unsubscribe**, the process is similar: send a blank email message to `users-unsubscribe@PROJECT.apache.org` from the address with which you
subscribed.

In each case, you'll receive a confirmation email with further
instructions.

## Other communication channels

Some projects use other communication channels, such as Slack, Discord,
or WeChat. The project lists these on its website (we hope).

## Mailing list etiquette

What you send to ASF mailing lists is [archived, publicly, forever][1]. But
that's not the only reason for observing basic email etiquette. We
expect you to conduct yourself politely on our mailing lists, because
this is where we work, communicate, and build community. Here's a few
tips. See also [general etiquette tips][2].

### Meaningful subject lines

Your subject line largely determines whether anyone reads what you
write. Try to summarize the topic that you wish to discuss as concisely
as possible.

If an email thread starts to diverge *substantially* from the original topic, change the
subject line to reflect the direction that the thread has taken.

### Inline vs top-posting

Most modern email clients default to **top-posting** - that is, putting the
entire reply to a message above the quoted body of the message to which
you are replying.

We encourage you, instead, to respond **inline** - that is, put each
response after the quoted paragraph to which you are responding, so that
the resulting message reads like a conversation. This makes it very
clear which points you are responding to. You can then also delete the
portions of the message that you are not responding to at all, making
the resulting message self-contained, and not forcing everyone to
re-read everything that has gone before in order to understand your
response.

### HTML and "rich text" messages

ASF communities tend to prefer plaintext email messages, rather than
HTML or other so-called "rich text". This makes messages more
consistently readable on multiple devices, multiple operating systems,
and multiple screen sizes. It also makes computer-consumption of these
message easier, for the purpose of translation, screen readers, and
other automatic ingestion and processing.

### Write so people will understand

When you speak to your friends and colleagues, you can, and
usually do, use idioms, slang, colloquialisms, metaphors, and other
locally-understood figures of speech.

But when you're writing to an open source mailing list, your audience is
much more diverse, including people all around the world, who are likely
to not understand some of the idioms and references that are familiar to your team.

Write clearly, plainly, and without resorting to figures of speech,
wherever possible. If you use slang or a metaphor, consider linking to a
definition or explanation. Remember that not everyone reading your
message speaks your language natively. Including them in the
conversation is essential to collaboration.

ASF mailing lists default to English, unless specified otherwise.

## Mailing list configuration

For committers and PMC members looking to route GitHub, issue tracker, and CI notifications or customize email subject lines via `.asf.yaml`, see [Mailing list configuration](/committers/mailing-list-configuration.html).


  [1]: https://lists.apache.org/
  [2]: https://community.apache.org/contributors/etiquette.html

<!--
TODO:

* Discuss "standard" mailing list tags (ie [DISCUSS], [VOTE], and so on)
-->
