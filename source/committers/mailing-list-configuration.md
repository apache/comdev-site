---
title: Mailing list configuration
tags: ["communication","mailing-lists","committers"]
---

# Mailing list configuration

Modern software development tools, including GitHub, your various ticket trackers, and CI tools, generate a lot of email. This can make your development mailing list difficult to approach for new contributors, as they appear as a wall of identical subject lines. This makes it hard for beginners to break into your project, and find out what's going on.

Here are some configuration tips for your mailing lists to cut through the noise and make your project's lists more approachable and welcoming. For general guidance on subscribing to and participating on ASF mailing lists, see [Mailing lists](/contributors/mailing-lists.html).

Infra provides tooling to control automatically sent emails. There are generally two important parts:

1. Where notifications should be sent
2. How the subject lines should be formatted

Both of these settings are configured in your repository's `.asf.yaml` file. Please refer to the full [documentation of `.asf.yaml` features](https://github.com/apache/infrastructure-asfyaml/blob/main/README.md).

{{% toc %}}

## Configuring where to send things

In order to configure where to send emails, please add or update the `notifications` section in your `.asf.yaml`:

```yaml
notifications:
  commits:      commits@foo.apache.org
  issues:       dev@foo.apache.org
  pullrequests: dev@foo.apache.org
  jobs:         dev@foo.apache.org
  discussions:  dev@foo.apache.org
```

This sends most activity to your `dev` list. Some projects send some of these to other lists, as the amount of email sent from GitHub was too excessive. The next section explains how to make this flood of emails manageable.

One thing that might be annoying, especially for projects with many third-party dependencies, is that dependabot can flood your mailing list with atomic mini pull requests.

In many projects, we therefore forward dependabot emails to the `commits` list:

```yaml
notifications:
  commits:      commits@foo.apache.org
  issues:       dev@foo.apache.org
  pullrequests: dev@foo.apache.org
  jobs:         dev@foo.apache.org
  discussions:  dev@foo.apache.org
  # Send dependabot PRs to commits@ instead
  pullrequests_bot_dependabot: commits@foo.apache.org
```

## Configuring the subject lines of the emails being sent

If you do not explicitly manage the subject lines, the defaults are as follows (valid starting October 1st 2023):

```yaml
github:
  custom_subjects:
    new_pr: "[PR] {title} ({repository})"
    close_pr: "Re: [PR] {title} ({repository})"
    comment_pr: "Re: [PR] {title} ({repository})"
    merge_pr: "Re: [PR] {title} ({repository})"
    new_issue: "[I] {title} ({repository})"
    comment_issue: "Re: [I] {title} ({repository})"
    close_issue: "Re: [I] {title} ({repository})"
    catchall: "[GH] {title} ({repository})"
    new_discussion: "[D] {title} ({repository})"
    edit_discussion: "Re: [D] {title} ({repository})"
    close_discussion: "Re: [D] {title} ({repository})"
    close_discussion_with_comment: "Re: [D] {title} ({repository})"
    reopen_discussion: "Re: [D] {title} ({repository})"
    new_comment_discussion: "Re: [D] {title} ({repository})"
    edit_comment_discussion: "Re: [D] {title} ({repository})"
    delete_comment_discussion: "Re: [D] {title} ({repository})"
```

In general, you can use any of the following variables in your custom subject lines (some only apply to certain types of messages, as noted below):

- `{action}`: The generic action that happened (created/deleted/edited)
- `{user}`: The GitHub user that initiated the action
- `{title}`: The title of the discussion that was affected
- `{category}`: The category slug for the discussion
- `{url}`: The URL for the discussion or comment that was affected (Discussions)
- `{link}`: The URL for the issue or PR that was affected (PRs and Issues)
- `{body}`: The body of text, either the discussion itself or a comment
- `{action_human}`: If a comment happened, a human-readable representation of the action
- `{recipient}`: The mailing list this was sent to
- `{unsub}`: The unsubscribe address of the mailing list this was sent to
- `{pr_id}`: The GitHub pull-request id related to the action (PRs)
- `{issue_id}`: The GitHub issue id related to the action (Issues)

If your project uses multiple GitHub repositories, we recommend using the `repository` variable to let people know which repo the email is related to. If your project is a single-repo project (or for the other repositories GitHub integration is not enabled or not used much), feel free to remove that part:

```yaml
github:
  custom_subjects:
    new_pr: "[PR] {title}"
    close_pr: "Re: [PR] {title}"
    comment_pr: "Re: [PR] {title}"
    merge_pr: "Re: [PR] {title}"
    new_issue: "[I] {title}"
    comment_issue: "Re: [I] {title}"
    close_issue: "Re: [I] {title}"
    catchall: "[GH] {title}"
    new_discussion: "[D] {title}"
    edit_discussion: "Re: [D] {title}"
    close_discussion: "Re: [D] {title}"
    close_discussion_with_comment: "Re: [D] {title}"
    reopen_discussion: "Re: [D] {title}"
    new_comment_discussion: "Re: [D] {title}"
    edit_comment_discussion: "Re: [D] {title}"
    delete_comment_discussion: "Re: [D] {title}"
```

### Using the old defaults (prior to October 1st 2023)

If for any reason you would like to use the old defaults that were valid prior to October 1st 2023, use the following configuration:

```yaml
github:
  custom_subjects:
    new_pr: "Created: PR {repository}/#{pr_id}: {title}"
    close_pr: "Closed: PR {repository}/#{pr_id}: {title}"
    comment_pr: "Commented: PR {repository}/#{pr_id}: {title}"
    merge_pr: "Merged: PR {repository}/#{pr_id}: {title}"
    new_issue: "Created: Issue {repository} {title}"
    comment_issue: "Commented: Issue {repository} {title}"
    close_issue: "Closed: Issue {repository} {title}"
    catchall: "Updated: {repository}/#{issue_id}: {title}"
    new_discussion: "Created: Discussion {repository}: {title}"
    edit_discussion: "Edited: Discussion {repository}: {title}"
    close_discussion: "Closed: Discussion {repository}: {title}"
    close_discussion_with_comment: "Closed: Discussion with comment {repository}: {title}"
    reopen_discussion: "Reopened: Discussion {repository}: {title}"
    new_comment_discussion: "Commented: Discussion {repository}: {title}"
    edit_comment_discussion: "Edited a comment: Discussion {repository}: {title}"
    delete_comment_discussion: "Deleted a comment: Discussion {repository}: {title}"
```

## Conclusion

Custom templates help make GitHub content readable on your mailing list, so it does not feel as overwhelming as the defaults. Moving dependabot to the `commits` list also reduces low-signal email volume.

We strongly encourage projects to keep as much discussion as possible on their main mailing list. If your project is larger and the volume is still high enough to overwhelm people, consider directing some automated content to other lists.

Simply directing all GitHub content to dedicated mailing lists or lists nobody reads does not help keep community knowledge accessible. Even if it is "on the list" somewhere, it does not serve the reasoning behind "If it didn't happen on the list, it didn't happen."
