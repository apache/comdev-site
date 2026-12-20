---
title: Apache Local Community chapters
url: /alc/chapters/
# Keep one Markdown file per chapter as the data model, but do NOT generate
# a standalone page for each one. The cascade makes every chapter headless
# (render: never) while still listable in LOCAL collections (list: local),
# so this page's `.Pages` can render them inline and the map/list shortcodes
# can enumerate them. A chapter that outgrows the wiki and wants its own page
# simply sets `build: { render: always }` in its own front matter, which
# overrides this cascade; the list and map then link to that page instead of
# the wiki. (Hugo "glossary" build-options pattern.)
cascade:
  - build:
      list: local
      render: never
# The cascade above also applies to this page itself, which would leave
# /alc/chapters/ unrendered (a 404). Its own build options override that.
build:
  list: always
  render: always
---

# Apache Local Community chapters

ALC chapters are local groups of Apache and open source enthusiasts who
meet in their town or city: running meetups, talks, and workshops,
welcoming students and newcomers, and bringing Apache project users and
developers together face to face.

Each chapter below links to its own page, with its organizers and
members, events, reports, and team meetings. You can also find the
chapters on the [map](/alc/#find-a-chapter-near-you).

To get in touch with a chapter, email
[dev@community.apache.org](mailto:dev@community.apache.org) with `[ALC]`
and the chapter's name at the start of the subject line, or join the
`#alc` channel on [the ASF Slack](https://infra.apache.org/slack.html).

## Chapters

{{< alc_chapter_list >}}

## Don't see your town or city?

There is a single ALC chapter per town or city, and new chapters are
always welcome. Find out how to [start a chapter](/alc/start-a-chapter.html),
and read the [organizer guide](/alc/organizers.html) for practical advice
on running one.
