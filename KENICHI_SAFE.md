# Kenichi Safe FanBox

This fork is a safer personal version of FanBox for local agent work.

## What Changed

- File APIs are limited to one safe workspace.
- Default safe workspace: `~/FanBoxSafeWorkspace`.
- Override with `FANBOX_SAFE_ROOT=/absolute/path`.
- Mutating local API calls require a per-run token.
- POST Origin checks must match the app port exactly.
- GitHub update checks are disabled.
- Claude usage API and local Claude credential reads are disabled.
- AI organize auto-agent launch is disabled.
- Release wizard command generation is disabled.
- HTML preview gets a restrictive CSP and cannot connect to external networks by default.
- Desktop screenshot watcher is disabled.

## Start

Desktop app:

```bash
npm install
npm run safe:app
```

Web-only mode:

```bash
npm install
npm run safe
```

Use a custom workspace:

```bash
FANBOX_SAFE_ROOT="/Users/kenichi/Documents/Codex/safe-agent-workspace" npm run safe:app
```

## How To Use It

1. Put only low-risk projects and files inside the safe workspace.
2. Open FanBox with `npm run safe:app`.
3. Browse files on the left.
4. Preview code, Markdown, images, PDFs, and HTML in the middle.
5. Open the terminal panel when you want to run Claude Code, Codex, git, tests, or local scripts.
6. Keep secrets out of the safe workspace unless you intentionally want an agent to read them.

## Remaining Risks

This is not an OS sandbox.

The embedded terminal is a real shell. A human or agent can still run commands such as `cd ~` or read files outside the safe workspace if the operating system account allows it.

For sensitive work, run this fork in a separate macOS user account or a disposable VM, and keep Dragon, OBC, second-brain, credentials, and private customer files outside that account.

## Recommended Workspace Pattern

Use one folder as the agent playground:

```text
~/FanBoxSafeWorkspace/
  scratch/
  cloned-repos/
  inputs-to-share-with-agent/
  outputs/
```

Copy in only the files you are comfortable exposing to local agents.
