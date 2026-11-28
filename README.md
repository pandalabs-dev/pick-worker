# pick-worker

A Claude Code skill that chooses the worker for every delegated task: which model does it, and on which subscription. Owner order of 2026-11-13: each task gets a short difficulty score from 1 to 100, then the worker that fits the difficulty. Owner order of 2026-11-28: Codex first, until 3 % of its week is left; Claude subagents only after that.

This repo is the source of the skill. The installed copy lives in `~/.claude/skills/pick-worker/`.

## What it does

The orchestrator loads the skill before each subagent launch (an Agent call, a Workflow `agent()` call, a `codex-operator` task), scores the task in its head and runs one command:

```
~/.claude/skills/pick-worker/scripts/pick-worker 62
codex gpt-6.1-sol effort=xhigh supervisor=opus | score 62 hard | claude week 74 %, codex week 12 %: codex first, below 97 %
```

| Score | Tier | Codex side | Claude side |
|---|---|---|---|
| 1 to 15 | inline | (none) | the orchestrator does it itself |
| 16 to 35 | easy | `gpt-6-luna` | Opus 5.5 |
| 36 to 60 | standard | `gpt-6.1-terra` | Opus 5.5 |
| 61 to 80 | hard | `gpt-6.1-sol` | Opus 5.5 |
| 81 to 100 | hardest | `gpt-6-astra` | Fable 5.2 while the Fable share is below 80 %, else Opus 5.5 |

- Codex goes first: it gets every task while its week is below 97 % (3 % left), whatever Claude's week shows. The stop is `CODEX_STOP` in `scripts/pick-worker`.
- `--claude-only "<reason>"` keeps a task on Claude: landing on `main`, merges into `main`, branch or tag deletion, history rewrites, releases; secrets and live systems; browser and simulator gates; tasks that need MCP tools. Commits and pushes of the task's working branch are done by Codex and are no reason for it.
- Codex is skipped when its usage is unknown (no `codex` binary, no Codex account in Altseat, numbers still older than 30 minutes after one refresh, a login the refresh reports as not usable) or at 97 % of its week or more. Those are the only cases where a task without `--claude-only` goes to Claude.
- Codex effort is always `xhigh`. A Codex pick names its supervisor, who runs Codex through `codex-run` and verifies the result by the contract `~/.claude/agents/codex-operator.md`: `supervisor=main` (easy tier) is the main session itself, `supervisor=sonnet` (standard) a `codex-operator` on Sonnet 5.5, `supervisor=opus` (hard, hardest) a `codex-operator` on Opus 5.5. Codex commits and pushes the task's branch itself; the supervisor checks the commits and lands nothing without the orchestrator.
- Every pick is appended to `${XDG_STATE_HOME:-$HOME/.local/state}/pick-worker/picks.log` (UTC time, a tab, the line). `PICK_WORKER_LOG=<path>` moves it, `PICK_WORKER_LOG=off` turns it off.

## Running Codex: `codex-run` and `codex-rules.md`

```
~/.claude/skills/pick-worker/scripts/codex-run --model <id> --task <file> --out <dir> [--workspace <dir>] [--resume <thread_id>] [--no-git] [--print-cmd]
```

- `scripts/codex-run` runs one task on `codex exec` with effort `xhigh`, in the foreground, and prints `thread_id=`, `last=`, `events=` and `exit=`. Output goes to `--out`, which must not be inside a repo unless git ignores it there.
- It puts `scripts/codex-rules.md` (the owner's run rules: scope, no secrets, what Codex may do in git and on GitHub) and the workspace and branch in front of every new task. A `--resume` repeats every override and only says that the rules still hold.
- Sandbox: on macOS a permission profile passed with `-c` overrides that lets Codex write the workspace and its git folder (for a worktree also the main `.git` and `.git/worktrees/<name>`) and reach the network, so it can commit and push. `--no-git` leaves the git folder read only. On Linux the same profile when it runs, else `--sandbox danger-full-access` on the hosts in `FULL_ACCESS_HOSTS` (only `claudeworker`), else exit 3. It never passes `-s` together with the profile and never edits `~/.codex/config.toml`.
- `--print-cmd` shows the command and the chosen sandbox and runs nothing.

The full instructions for the orchestrator are in `SKILL.md`. The rule that orders its use is `~/.claude/rules/delegation.md`, points 2 and 3.

## Guard

A PreToolUse hook on Agent, Task and Workflow can run `scripts/pick-guard` to require a pick line in delegated briefs and check the chosen model. Put the output in the brief as `Worker pick: <line>`. Set `PICK_GUARD=off` to switch it off for one shell. The guard needs `jq` and fails open if it is unavailable.

## Requirements

- Altseat on PATH or at `~/.local/bin/altseat`. The script reads `altseat list` and runs `altseat usage refresh` once when the numbers are older than 30 minutes.
- For Codex picks: the `codex` CLI on PATH and a Codex account registered in Altseat (`altseat list` shows a `Codex` section with a weekly number). Without it every pick is a Claude pick, and the output line says why.
- bash 3.2 or later. No other dependencies. The same file runs on macOS and Linux.

## Install

```
./install.sh
```

It runs the tests, then copies `SKILL.md`, `scripts/pick-worker`, `scripts/pick-guard`, `scripts/codex-run` and `scripts/codex-rules.md` into `~/.claude/skills/pick-worker/`. On the owner's machines `~/.claude/skills` is synced between the Mac and the box `claudeworker` (Mutagen session `claude-skills`), so one install reaches both; running it on both is harmless.

## Change it

1. Edit `scripts/pick-worker` or `SKILL.md` here, never the installed copy.
2. `bash tests/run-tests.sh`. The picker cases are in `tests/cases.sh`; they use `--usage` or the stand-in `tests/fake-altseat`, never the real Altseat or Codex. The `codex-run` checks are in `tests/codex-run-tests.sh` and use the stand-in `tests/fake-codex`. After an intended change of behaviour: `bash tests/cases.sh > tests/expected.tsv`, read the diff.
3. `./install.sh`, commit, push.

When the tiers, the model ids or the limits change, change the table in `SKILL.md`, this README and `~/.claude/rules/delegation.md` point 3 together.

## State and decisions

- 2026-11-13: built on the owner's order, installed on the Mac and on the box `claudeworker` (`~/.claude/skills/pick-worker/`, the same files on both; 42 test cases pass on both). The rules `~/.claude/rules/delegation.md` (points 2, 3, 5, 6, 10) and `~/.claude/agents/codex-operator.md` (point 5) point at it. Sessions on the box use it since that day.
- The ranking (the five score questions, the tier bounds, the model per tier, the 80 % Fable limit) is the orchestrator's design; the owner left it open ("rangiranje odredi sam"). The Codex stop of 97 % is the owner's "2-3 %" of 2026-11-28, taken at 3 % left.
- Until 2026-11-28 the side with the lower weekly percentage got the task (Codex against the ACTIVE Claude account only, a side at 95 % or more skipped). The owner replaced that with Codex first, see History. Claude's week no longer decides the side; it is still printed in the pick line.
- A Codex pick runs through `codex-run` under a Claude supervisor (the main session, or a `codex-operator` on Sonnet 5.5 or Opus 5.5), not through the Codex plugin, whose forwarder does not verify results. So part of the usage of a Codex task still lands on Claude.
- The box needed one setup step: its Codex login was not registered in Altseat, so every pick there was a Claude pick. Fixed with `altseat add personal --provider codex --primary`. A new machine needs the same.
- On the box the Codex sandbox cannot run commands (`bwrap`, see `delegation.md` point 10a); `codex-run` uses `--sandbox danger-full-access` there by the owner's permission, and only there (`FULL_ACCESS_HOSTS`).
- Not built: a check that a Codex pick really ran on Codex.

## History

- 2026-11-28, Codex first. The owner: "ajde da poporavimo pick worker da koristi codex do 2-3% preostalog usage uvek, da ga forsira pa tek onda nase subagente" and "da iscedimo codex uvek koliko mozemo". The picker no longer balances the two subscriptions: Codex gets every task while its week is below 97 %, Claude only at 97 % or more, when the Codex numbers are unknown, or with `--claude-only`. On that day the pick log held 209 picks: 60 Codex, 149 Claude, of which 117 were `--claude-only` and 32 went to Claude because it had used less of its week. The `--claude-only` list is unchanged.

- 2026-11-13, guard for delegated work. The owner: "pick-worker mora sam da se aktivira ... mora da uvek da ima context o tome da da treba da koristi pick-worker". Added `scripts/pick-guard` for PreToolUse hooks.

- 2026-11-13, Codex gets git and GitHub. The owner: "ajde da damo i codexu pristup githubu i sve sto mu treba da moze ekvivalentnije da se deli rad izmedju claude i codexa". Added `scripts/codex-run` and `scripts/codex-rules.md`: Codex commits and pushes the task's working branch itself, so commits are no longer a reason for `--claude-only`; landing on `main`, merges into `main`, branch and tag deletion, history rewrites and releases stay on Claude. A Codex pick now names a lighter supervisor where the task allows it. On the lighter supervisor: "zasto da ne, ako nece narusiti kvalitet radnji moze"; on the main session as supervisor: "i zar nadzornik ne moze da bude glavni fable 5.2 session ? i to ima smisla". The tier bounds and the supervisor per tier (easy: main session, standard: Sonnet 5.5, hard and hardest: Opus 5.5) are the orchestrator's design. Each pick is now logged.
  - The first commit made and pushed through `codex-run` was this line (Mac, worktree, 2026-11-13).
  - The first commit pushed through `codex-run` from the box `claudeworker` was this line (Linux, full access, 2026-11-13).
