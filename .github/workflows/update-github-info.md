---
name: update-github-info
description: Keep the GitHub Info page current with practical, officially sourced updates for developers.
intent: Keep GitHub Info useful and current with concise, practical, officially sourced GitHub guidance for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
checkout: {}
network:
  allowed:
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    base-branch: main
    draft: false
    allowed-files:
      - site/content/github-info.md
    max-patch-files: 1
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before editing. Fetch `https://github.blog/latest/`, `https://github.blog/changelog/`, and the Awesome Copilot workflows at `https://awesome-copilot.github.com/workflows/` with the web-fetch tool. Follow relevant official source links as needed to verify details.

Select only new, relevant updates that help developers learn GitHub faster. Keep summaries short and practical, preserve the page's existing structure and useful content, and link each update to its specific GitHub Blog, Changelog, or Awesome Copilot workflows source. Do not invent details, repeat existing content, or include an item whose source cannot be verified.

Edit only `site/content/github-info.md`. If the sources have no relevant new information or the page needs no meaningful change, call `noop` with a brief reason. If required files or source pages cannot be accessed, do not guess; report the task incomplete.

When the page changes, use the configured `create-pull-request` safe output to open a ready-for-review PR against `main` for Mona. Summarize the updates and cite their source URLs in the PR description. Never write directly to `main` or use another write mechanism.
