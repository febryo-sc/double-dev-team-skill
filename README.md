# double-dev-team

A Claude Code skill that spawns a six-agent dev team in Herdr (Sr PM, Principal Engineer, and two Engineer + QA pairs), with your session as orchestrator.

## Prerequisites

> [!IMPORTANT]
> This skill only works inside **Herdr**, the terminal multiplexer for coding agents. Without it the skill stops immediately.

- **Herdr** installed ([herdr.dev](https://herdr.dev)), with Claude Code running inside a Herdr session (`HERDR_ENV=1`)
- **Claude Code**, with a default permission mode that lets agents work without asking, such as `auto`. The six agents start in your default mode; in an ask-first mode each one stops at its first edit or command, and you approve prompts in six panes.
- Access to `claude-opus-5-5[1m]` (Opus 5.5 with the 1M-token context window): the four engineers and QAs run on it, the PM and Principal on your default model. Six agents run at once, so expect heavy usage. Name other models in your request to change this.

## Install

With the [skills CLI](https://www.npmjs.com/package/skills):

```sh
npx skills add febryo-sc/double-dev-team-skill -g -a claude-code
```

Or manually:

```sh
git clone https://github.com/febryo-sc/double-dev-team-skill ~/.claude/skills/double-dev-team
```

Then run `/double-dev-team` from Claude Code inside Herdr.

### As a plugin (needed for `/double-dev-team:qa`)

The QA-only command lives in a plugin, because only plugins get the `name:command` form:

```sh
claude plugin marketplace add febryo-sc/double-dev-team-skill
claude plugin install double-dev-team@double-dev-team
```

The plugin carries both commands: `/double-dev-team:double-dev-team` (the full team) and `/double-dev-team:qa`. Update with `claude plugin update double-dev-team@double-dev-team`.

## Update

If you installed with the skills CLI:

```sh
npx skills update double-dev-team -g
```

If you cloned manually:

```sh
git -C ~/.claude/skills/double-dev-team pull
```

Then start a new Claude Code session so it loads the new version.

## Usage

Start Claude Code in a Herdr pane, in your project folder, and give the team a task:

```text
/double-dev-team add CSV export to the orders page: a button that downloads the current filtered list
```

You can also just ask in plain words, for example "use the double dev team to build ...".

### What happens

1. **Spawn.** Your session becomes the Orchestrator. It opens a new Herdr tab with six Claude agents in a 3x2 grid:

   ```text
   ┌──────────────┬──────────────────────┬──────────────────────┐
   │ Sr PM        │ Team A - Sr Engineer │ Team B - Sr Engineer │
   ├──────────────┼──────────────────────┼──────────────────────┤
   │ Principal    │ Team A - Sr QA       │ Team B - Sr QA       │
   └──────────────┴──────────────────────┴──────────────────────┘
   ```

2. **Plan.** The Sr PM writes the backlog and acceptance criteria. The Principal Engineer writes the design and splits the files so no two agents edit the same file.
3. **You decide.** The Orchestrator brings you the open questions with a recommendation. No code is written until you approve the plan, unless you told it to skip plan approval.
4. **Build.** One engineer lands the shared types and schema first. Then both teams build in parallel, and each QA tests and reviews its engineer's work.
5. **Verify and report.** The Orchestrator runs typecheck, lint and tests itself, then tells you what was built, what was checked and what was not.

### Example: CSV export

For the task above, a typical split is:

- **First**: the Team A engineer lands the shared request and response types alone, so neither team guesses the contract.
- **Team A**: the backend endpoint that streams the filtered orders as CSV, with tests.
- **Team B**: the export button on the orders page, which calls the endpoint with the current filters, with a browser check.
- **Principal Engineer**: the docs and changelog entry, written from the finished code.

### QA only

To test or review work that already exists, without the PM and the engineers:

```text
/double-dev-team:qa the CSV export on the orders page
```

The Orchestrator starts one Sr QA agent in a Herdr pane. It reviews the code, runs and adds tests, checks the UI in Chrome when there is one, and reports defects. It writes test files only and fixes nothing; the Orchestrator re-checks the findings before reporting them to you. With no target named, it tests your uncommitted changes, or the last commit when the tree is clean.

### Good to know

- Watch the team tab to follow progress. Talk only to the Orchestrator; it relays to the agents.
- The agents never commit or push. The Orchestrator commits only when you ask.
- When the work is done, the agents stay idle in their tab. Ask the Orchestrator to close the team when you no longer need it.
