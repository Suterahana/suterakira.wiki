# Git

General guidelines for git workflow

Branches naming scheme and structure:

- `master` - latest release
- `release/<release_ver>`
  - `develop` - latest dev branch
    - `feature/<feature_name>`
    - `refactor/<feature_name>`
    - `bugfix/<bug_name or id>`
- `/tool/<tool_name>`

Commit messages will start with associated issue if any (ex. `#3 Initial commit`)
