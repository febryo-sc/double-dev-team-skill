# double-dev-team

A Claude Code skill that spawns a six-agent dev team in Herdr (Sr PM, Principal Engineer, and two Engineer + QA pairs), with your session as orchestrator.

## Prerequisites

> [!IMPORTANT]
> This skill only works inside **Herdr**, the terminal multiplexer for coding agents. Without it the skill stops immediately.

- **Herdr** installed, with Claude Code running inside a Herdr session (`HERDR_ENV=1`)
- The **`herdr` skill** installed in Claude Code (this skill loads it for every Herdr command)
- **Claude Code**

## Install

With the [skills CLI](https://www.npmjs.com/package/skills):

```sh
npx skills add febryo-sc/double-dev-team -g -a claude-code
```

Or manually:

```sh
git clone https://github.com/febryo-sc/double-dev-team ~/.claude/skills/double-dev-team
```

Then run `/double-dev-team` from Claude Code inside Herdr.
