---
name: update-github-info
description: Keep the GitHub information page current with official GitHub Blog and Changelog updates.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
network:
  allowed:
    - github.blog
    - github.com
tools:
  edit:
  web-fetch:
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    base-branch: main
    draft: false
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Read `notes/mona-notes.md` and follow its editorial guidance.

Fetch and review:

- https://github.blog/latest/
- https://github.blog/changelog/

Compare those official sources with `site/content/github-info.md`. Update only
that file with concise, practical information that helps developers learn
GitHub faster. Mention the source whenever a change comes from the GitHub Blog
or GitHub Changelog. Do not invent details, repeat existing information, or
make unsupported claims.

When the update is meaningful, use the `create-pull-request` safe output to
open a pull request for Mona to review. Use a clear title and summarize the
source-backed changes in the pull request body. If no meaningful update is
available, use `noop` and do not create a pull request.
