# Git

General guidelines for git workflow

Branches naming scheme and structure:

- `master`
- `release/<release_ver>`
  - `develop` - latest dev branch
    - `feature/<issue-id>-<feature-name>`
    - `backend/<issue-id>-<feature-name>`
    - `refactor/<issue-id>-<feature-name>`
    - `bugfix/<issue-id>-<bug-name>`
- `/tool/<issue-id>-<tool-name>`

Commit messages will start with associated issue if any (ex. `#3 - Initial commit`)

Example branch name: `feature/5-space-travel`