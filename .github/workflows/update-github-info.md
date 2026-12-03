---
name: update-github-info
description: Draft practical, sourced updates for Mona's GitHub Info website.
intent: Keep Mona's GitHub Info website current with practical, sourced updates from official GitHub news.
strict: true
on:
  schedule:
    - cron: '17 9 * * *'
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[mona] "'
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` and the existing `site/content/github-info.md`.
Fetch both https://github.blog/latest/ and https://github.blog/changelog/.
Use the notes to select recent, verified information that is practical for
developers and fits the site's existing themes. Cite the source when adding
information from either page, and preserve useful existing content.

Edit only `site/content/github-info.md`. If either required source cannot be
read, use `report_incomplete` rather than guessing. If the sources contain no
useful, substantiated update that is not already covered, use `noop` with a
brief reason.

For a substantive update, use `safe-outputs` with `create-pull-request` to open
a draft pull request for Mona to review. Give it a title that mentions Mona or
GitHub Info, and summarize the changes and their sources in the pull request.
Do not write directly to `main` or use any other write path.
