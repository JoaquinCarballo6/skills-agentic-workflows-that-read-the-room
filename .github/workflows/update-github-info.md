---
name: update-github-info
description: Update GitHub info from blog and changelog
emoji: 📰
on:
  schedule:
    - cron: '0 9 * * *'
  workflow_dispatch: {}
permissions:
  contents: read
  pull-requests: read
strict: true
network:
  allowed:
    - defaults
    - github.blog
    - github.com
    - awesome-copilot.github.com
engine: copilot-sdk
tools:
  edit:
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [default]
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info from Blog and Changelog

You are updating the GitHub information file based on the latest blog posts and changelog entries.

## Instructions

1. Read the notes in `notes/mona-notes.md` to understand the context and requirements.

2. Fetch the latest GitHub blog posts from https://github.blog/latest/

3. Fetch the latest GitHub changelog from https://github.blog/changelog/

4. Fetch the Awesome Copilot workflows from https://awesome-copilot.github.com/workflows/

5. Based on the fetched content and the notes, update `site/content/github-info.md` with the latest GitHub information.

6. Create a pull request with the updated file for Mona to review. 

Use `report_incomplete` if any required files are missing or if you cannot fetch the necessary content.
