# Git

General guidelines for git workflow

Branches naming scheme and structure:

- `master` - latest release
- `release/<release_name>`
  - `develop` - latest dev branch
    - `feature/<feature_name>`
    - `refactor/<feature_name>`
    - `bugfix/<bug_name or id>`
- `/tool/<tool_name>` - tools, never merged into master
  - `git switch --orphan <tool_name>`
