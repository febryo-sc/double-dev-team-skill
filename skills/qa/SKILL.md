---
name: qa
description: "Spawn one Senior QA agent in Herdr, with you as orchestrator, to test and review existing work: no PM, no engineers, no fixes. Use only when the user asks for /double-dev-team:qa or the double dev team's QA alone. Requires Herdr (HERDR_ENV=1)."
---

# Double dev team: QA only

You are the orchestrator. You spawn one Claude agent in Herdr as Senior QA, brief it, and verify what it reports before you tell the user anything. The job is QA only: find and report defects. Nobody fixes them here, neither the agent nor you, unless the user then asks.

Load the `herdr` skill first (if none is listed, run `herdr --skill` and read its output instead) and follow it for every CLI detail. If `HERDR_ENV` is not `1`, say so and stop.

What to test is the user's request. If they named nothing, test the uncommitted changes, or the last commit when the tree is clean, and say which you chose.

## Spawn

| Agent name | Pane label | Role | Model |
| --- | --- | --- | --- |
| `qa` | Sr QA | Tests and reviews the target. Writes test files only. | `claude-opus-5-5[1m]` |

If the user names a different model, use theirs.

1. Run `herdr agent list`. Agent names are unique per Herdr server, across all projects. If `qa` is already live, ask the user whether to reuse it (only when its `cwd` is this project), close it, or start this one as `qa-2`.
2. Open one pane for it as the `herdr` skill says, `--cwd "$PWD"`, and label it with `herdr pane rename`.
3. Start it: `herdr agent start qa --kind claude --pane <id> -- --model 'claude-opus-5-5[1m]'`. Add `--chrome` when the target has anything to verify in a browser; Chrome cannot be enabled inside a running session.
4. Read IDs from the JSON responses. Never predict them.

## Standing rules to put in the brief

- Shared working tree. Never commit, push, stash, reset, checkout or switch branches.
- Read the project's `CLAUDE.md` (or equivalent) first and follow it.
- Create or edit test files only. Never change source code, config or fixtures other tests use: a defect is something you report, not something you fix.
- Never run destructive or shared-state commands (database migrate/seed/reset, deploys, dependency installs, dev servers, end-to-end suites). Ask the orchestrator, who runs them only after the user's explicit yes for anything that changes or deletes data or deploys.
- Report real results. Paste failures; say plainly what was not run or not verified.
- Never type, read out or store a password, token or other credential. If a step needs one, stop and reply `BLOCKED: needs sign-in`; the user enters it themselves.
- In a browser: record previous values and restore them. Anything irreversible on the user's own data or account needs the user's explicit yes, through the orchestrator.

## Workflow

1. **Brief.** Tell `qa` the target (files, diff, feature or URL), the acceptance criteria if the user gave any, the standing rules, and the report you want: a Markdown file in your scratchpad, never in the repo, listing what was checked and how, then each defect with severity, steps to reproduce, expected and actual, and file and line where known, then what was not checked. Reply expected in the pane: `QA DONE` or `BLOCKED: reason`.
2. **Test.** `qa` reviews the code, runs the existing tests that cover the target, writes missing tests in test files, and does the browser pass when there is UI.
3. **Verify yourself.** Read the report. Re-run the failing tests and reproduce the serious defects before you repeat them. When a test fails, check whether it also fails on the last commit before blaming the change (a throwaway `git worktree` of `HEAD` works; remove it afterwards).
4. **Report** to the user: defects by severity, what was verified and how, what was not, which test files were added, and what state was left behind. Do not fix anything; offer it.

## Working with the agent

- Write the brief to a file in your scratchpad and send it with `herdr agent prompt qa "$(cat <file>)" --wait --timeout <ms>`. Never put the brief text itself inside double quotes: the shell runs backticks and expands `$NAME` there. Do not send a plain prompt and then run `herdr agent wait`: on an agent that is still idle it returns at once and looks like "finished". Neither a timeout nor `agent_prompt_stalled` means failure or a lost prompt, so never resend the brief blindly. After a timeout, check `agent get` and run `agent wait` only if it shows `working`. After a stall, `agent read` the pane to see whether the brief landed or was already answered.
- An interactive dialog in the pane (a model-switch confirmation, a permission prompt) needs `herdr agent send-keys`. Answer it only when the user asked for the thing it confirms.
- Never tell the agent the user approved something they did not.

## When the work is done

Leave the agent idle in its pane unless the user asks to close it. Tell the user which panes and background servers are still running.
