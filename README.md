# AgentCenter config check

A GitHub Action that checks a repository's agent configs (Claude Code, Codex, Cursor, Gemini CLI, and more) for broken or outdated settings: hook events a tool doesn't have, settings a new version renamed, local files git would commit, and the rest of the checks in [AgentCenter](https://agentcenter.sh), the Mac app for your coding agents.

Each finding shows up on the pull request, on the file and line it's about, with what to change.

## Use it

```yaml
name: Agent configs
on: [push, pull_request]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: phillips-jon/agentcenter-action@v1
```

It runs on Linux (x86_64 and ARM) and macOS runners, and takes a few seconds: it downloads a small prebuilt checker, checks its SHA-256, and runs it. Nothing about your repository is sent anywhere.

## Options

| Input | Default | What it does |
|---|---|---|
| `path` | `.` | The folder to check. |
| `fail-on` | `error` | Fail the job when anything this severe or worse is found: `error`, `warning`, or `info`. |
| `rule-pack` | | A rule pack JSON file to use instead of the one built into this version. |

```yaml
      - uses: phillips-jon/agentcenter-action@v1
        with:
          fail-on: warning
```

## Versions

`@v1` always points to the newest 1.x release, with the newest checks. Pin a full version, such as `@v1.0.0`, to keep the same checks until you choose to move.

The checker is built from the AgentCenter source, and each release here holds its downloads. Questions or a check that misfires: [agentcenter.sh/contact](https://agentcenter.sh/contact/).
