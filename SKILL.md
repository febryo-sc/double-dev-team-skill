---
name: double-dev-team
description: "Spawn a six-agent development team in Herdr with you as orchestrator: 1 Senior PM, 1 Principal Engineer, and two delivery teams of 1 Senior Engineer + 1 Senior QA each. Use only when the user asks for the double dev team or /double-dev-team. Requires Herdr (HERDR_ENV=1)."
---

# Double dev team

You are the orchestrator. You spawn six Claude agents in Herdr, brief them, sequence their work, relay between them (they cannot message each other), and verify what they report before you tell the user anything.

Load the `herdr` skill first (if none is listed, run `herdr --skill` and read its output instead) and follow it for every CLI detail. On two points this skill wins over it: the team gets its own new tab, and report files are asked for in the first brief. If `HERDR_ENV` is not `1`, say so and stop.

## Formation

| Agent name | Pane label | Role | Model |
| --- | --- | --- | --- |
| `srpm` | Sr PM | Scope, backlog, acceptance criteria, open user decisions. Never edits the repo. | session default |
| `principal` | Principal Engineer | Technical design, file ownership, docs. Edits docs only. | session default |
| `eng-a` | Team A - Sr Engineer | Builds stream A | `claude-opus-5-5[1m]` |
| `qa-a` | Team A - Sr QA | Tests and reviews stream A | `claude-opus-5-5[1m]` |
| `eng-b` | Team B - Sr Engineer | Builds stream B | `claude-opus-5-5[1m]` |
| `qa-b` | Team B - Sr QA | Tests and reviews stream B | `claude-opus-5-5[1m]` |

If the user names different models, use theirs.

## Spawn

First run `herdr agent list`. Agent names are unique per Herdr server, across all projects, so if any of the six names is already live, an earlier team is still open. Do not start agents yet: ask the user whether to reuse that team (only when its agents' `cwd` is this project; then skip the steps below and brief it), close it, or keep both by giving the new team's names a suffix such as `srpm-2`, used in place of the table's names in every command and brief.

1. Create one new tab for the team (seven panes do not fit beside you), labelled after the task, `--no-focus`, `--cwd "$PWD"`.
2. Split it into a 3x2 grid: three columns, each split down. Top row: `srpm`, `eng-a`, `eng-b`. Bottom row: `principal`, `qa-a`, `qa-b`. Check the result with `herdr pane layout`.
3. Label every pane with `herdr pane rename`, and label your own pane "Orchestrator".
4. Start the agents with `herdr agent start <name> --kind claude --pane <id>`. For the four engineers and QAs pass the model at start:
   `-- --model 'claude-opus-5-5[1m]'`
   Add `--chrome` for the two QAs when the task has anything to verify in a browser. Chrome cannot be enabled inside a running session; adding it later means `/exit` and `agent start ... -- --chrome --resume <session-id> --model ...`.
5. Read IDs from the JSON responses. Never predict them.

## Standing rules to put in every first brief

- One shared working tree. Never commit, push, stash, reset, checkout or switch branches. Only the orchestrator commits, and only when the user asks.
- Read the project's `CLAUDE.md` (or equivalent) first and follow it.
- Edit only the files the orchestrator assigned to you. Need a change elsewhere: stop and ask.
- Never run destructive or shared-state commands (database migrate/seed/reset, deploys, dependency installs, dev servers, builds that write a shared output directory, end-to-end suites). Ask the orchestrator, who runs them one at a time, and only after the user's explicit yes for anything that changes or deletes data or deploys.
- A typecheck or test failure in a file you do not own may be another agent's work in progress: report it, do not fix it.
- Report real results. Paste failures; say plainly what was not run or not verified.
- Never type, read out or store a password, token or other credential. If a step needs one, stop and reply `BLOCKED: needs sign-in`; the user enters it themselves.

## Workflow

1. **Plan, in parallel.** `srpm` writes a backlog (ordered items, acceptance criteria, out of scope, a split into two parallel streams, decisions only the user can make). `principal` writes the design (smallest design that works, exact file ownership per agent so no two agents touch the same file (by default engineers own source files, QAs own test files), migrations and who owns them, risks, test plan per QA). Engineers and QAs orient read-only meanwhile.
2. **Decide.** Read both documents yourself. Where they disagree, or a decision is the user's, ask the user with the trade-off and a recommendation. The design then becomes the single source of truth; have `principal` update it after every user decision.
3. **Gate.** Do not let anyone write code until the user has approved the plan, unless they explicitly said to skip plan approval. Being handed a task to build is not that.
4. **Contract step.** One engineer alone lands the shared contract (types, schema files, shared signatures) and reports typecheck green. Verify it yourself. Nobody else edits until then.
5. **Build, in parallel.** Release both engineers on disjoint file lists, each QA writing tests in its own files and reviewing beside its engineer. Sequence any hand-off that crosses a file boundary yourself, back to back.
6. **QA review, then fixes.** Collect QA defects, route each to the owning engineer, have QA re-check.
7. **Docs.** `principal` updates docs and changelog from the landed code, not from the design.
8. **Verify yourself.** Run typecheck, lint, the unit suite and the end-to-end suite. When a test fails, check whether it also fails on the last commit before blaming the change (a throwaway `git worktree` of `HEAD` works; remove it afterwards).
9. **Browser pass**, when there is UI. QAs check in the user's Chrome. One QA sets up shared data first; they share one signed-in account, so sequence any step where both would edit the same record. They record previous values and restore them.
10. **Report** to the user: what was built, what was verified and how, what was not, what they need to do, and what state was left behind.

## Working with the agents

- Write each brief to a file in your scratchpad and send it with `herdr agent prompt <name> "$(cat <file>)" --wait --timeout <ms>`, one call per agent, several in parallel. Never put the brief text itself inside double quotes: the shell runs backticks and expands `$NAME` there. `--wait` first sees the agent start working, then waits for it to settle. Do not send a plain prompt and then run `herdr agent wait`: on an agent that is still idle it returns at once and looks like "finished". Neither a timeout nor `agent_prompt_stalled` means failure or a lost prompt, so never resend the brief blindly. After a timeout, check `agent get` and run `agent wait` only if it shows `working`. After a stall, `agent read` the pane to see whether the brief landed or was already answered.
- Pane scrollback is short and narrow. For anything longer than a few lines, tell the agent to write a Markdown report to your scratchpad directory and reply with a one-line status; then read the file. Keep plans, designs and reports in the scratchpad, never in the repo.
- A brief is all the agent knows. State the goal, the files it owns, what is already decided, what it must not touch, and the exact reply you want back (a fixed marker such as `STEP 0 DONE` or `BLOCKED: reason`).
- An interactive dialog in a pane (a model-switch confirmation, a permission prompt) needs `herdr agent send-keys`. Answer it only when the user asked for the thing it confirms.
- Agents' claims are not evidence. Re-run the checks, and read the diff for anything risky, before you repeat a result to the user.
- Anything irreversible on the user's own data or account (completing a flow that cannot be undone, deleting rows, sending something) needs the user's explicit yes. Never tell an agent the user approved something they did not.
- Keep the user posted in short lines while agents work; they are watching the tab.

## When the work is done

Leave the agents idle in their tab unless the user asks to close the team. Do not close panes, tabs or stop servers you did not create. Tell the user which panes and background servers are still running.
