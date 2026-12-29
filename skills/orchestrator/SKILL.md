---
name: orchestrator
description: How to run a long multi-step investigation or fix campaign in Claude Code as an orchestrator. For each task, pick the cheapest subagent judged capable of it, delegate diagnosis but keep the decisions, protect the session's token budget, measure against written predictions, and keep a status record.
---

# Orchestrator

Use this when a task needs several subagents, background runs, or more than one
commit. Without these rules a single session can burn its usage limit on
default-model subagents and stall mid-flight.

## 1. Pick the cheapest agent that can do the job

Set `model` explicitly on every `Agent` call so no delegate inherits the default
model by accident.

| task shape | agent | model |
|---|---|---|
| "where is X", which file, which flag, list callers | `Explore` | its own (cheap) |
| read-only trace, comparison, report with numbers | `general-purpose` | `sonnet` |
| mechanical edit with a precise spec, run tests, format output | `general-purpose` | `sonnet`, or `haiku` for rote work |
| a decision that needs your judgment | do it yourself, or `fork` | default |

A delegate whose deliverable is a report rarely needs the strongest model; you
supply the judgment when the report comes back. If a trace really needs more
capacity, narrow its scope (one folder, one function, one day of logs) so it
cannot run to hundreds of thousands of tokens.

Check the usage numbers in each agent completion notification. If one delegate
used more than about 100k tokens, split the next task smaller.

## 2. Delegate diagnosis, keep judgment

- Read-only investigation is ideal delegate work. What to ship, how to measure
  it, the commit, and the status entries stay with you.
- Do not read large tool outputs yourself. Ask the delegate for the conclusion,
  the numbers, and `file:line` references. Do not tail an agent's transcript.
- Before delegating, gather the concrete facts yourself with cheap tools (one
  grep, one line of a log) so the brief is precise. A vague brief costs a full
  agent run.

## 3. Brief for a diagnosis agent

Include, in this order:

1. **Boundaries**: which paths are read-only, and that other runs may be using
   the same tree.
2. **Locations**: the relevant files, inputs, outputs, and the one scratch
   directory the agent may write to.
3. **Observations**: exact values, and any arithmetic already done. Name the
   first divergent item (the first bad row, day or file), not the worst one.
4. **Numbered questions**, each asking for `file:line` and numbers.
5. **Known traps** (stale comments, same-named fields, configs that differ from
   what runs).
6. **Deliverable**: a hypothesis with a predicted effect, not an
   implementation, and a request to mark each step as observed or inferred.

## 4. Protect the session

- Send long runs to the background (`run_in_background`) and wait for the
  notification. Do not poll with sleep loops.
- Do not edit source while a full test suite runs on the same tree. The commit
  must match the tree the suite validated, so queue the edit.
- If an agent stops on a rate or usage limit, relaunch the same brief on a
  cheaper model. Do not repeat work that already completed.
- Batch independent tool calls into one turn instead of many one-step turns.

## 5. Measure before you believe

- **Write the predicted number before running.** The gap between prediction and
  result is the clue.
- **Change one variable per measurement.** Two changes measured together can
  hide which one mattered.
- **Keep a control** that the change must not affect, and compare its output
  byte for byte (`cmp`), not just the headline metric.
- **Chase the first divergence.** A late collapse is usually the tail of an
  early cascade, and the early case is small enough to check by hand.
- **Grep before you code.** Confirm a flag or path is actually reached. Read the
  code; do not trust the config value alone.
- Record the commit each measurement was taken at.

## 6. Commit discipline

- Review `git diff --cached` before each commit, not just the file list.
- Do not `git add` a file another worker has open.
- One fix per commit, with its test, its measured numbers, and its status entry.
  Keep the suite green before each commit.
- When a conclusion is wrong, amend the record in place and say what it was.
  Note the scope a conclusion covers, not just the verdict.

## 7. Keep two files

- A **status file** (the record): a resume section at the top for a fresh
  context, a scoreboard, then findings newest first with mechanism, fix,
  prediction, and measurement. Update it after every measurement.
- A **strategy file** (the procedure): how to proceed next time, and the
  anti-patterns with the incidents behind them. Update it when a method lesson
  is learned, not when a number changes.

Tell the user in one line what you are about to do, give brief updates while
background work runs, and end each turn with a recap that stands alone.
