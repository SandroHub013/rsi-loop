# Security policy

## Reporting a vulnerability

Report privately — do not open a public issue.

- GitHub private advisories: **Security → Report a vulnerability** on this
  repository.
- Email: boni.alessandro997@gmail.com

Expect an acknowledgement within 3 working days and an assessment within
10.

## What this repository ships

Markdown only: a Claude Code skill (`rsi-loop/SKILL.md`), its reference
pack, and a docs page. No executable code, no dependencies, no install
script — the skill is copied into a skills directory and read by an
agent.

That makes the threat model unusual. The risk is not what this code does;
it is what the agent does after reading it.

## The instruction *is* the risk surface

`rsi-loop` tells an agent to run a development loop **indefinitely with
no human checkpoints**: pick a backlog item, change the code, run the
repo's own tests, typecheck and build, and commit if the gate is green.
When the backlog empties, the skill regenerates it from the project's
goal and keeps going.

That is the stated purpose, not a defect. But it means anyone running
this skill has granted an agent the standing ability to write and commit
to their repository without review, for as long as the loop runs.

Understand before running it:

- **The quality gate is the only reviewer.** The skill commits when
  tests, typecheck and build pass. A repository with weak tests gets weak
  review. It is explicit that a red gate means fix or revert and never
  commit red — that guarantee is only as strong as the gate itself.
- **`commit_target` decides the blast radius.** The `branch-pr` setting
  keeps changes behind a pull request, which leaves a human in the loop
  at merge time. Pointing the loop at a default branch removes that.
- **Backlog regeneration is unsupervised.** When the queue drains, the
  agent writes the next set of tasks from the project goal. Nobody
  approves that list before work starts on it.
- **A backlog file is executable intent.** `BACKLOG.md` steers an
  autonomous agent. Treat a pull request that edits it with the same
  care as one that edits CI configuration, and do not point the loop at
  a backlog from an untrusted source.

## Reporting something here

Worth reporting: an instruction in `SKILL.md` that would lead an agent to
act outside the repository it was pointed at, to weaken or bypass the
quality gate, to exfiltrate repository contents, or to widen its own
permissions.

Not a vulnerability in this repository: an agent misbehaving because the
host project's tests do not catch a regression. That is the gate's job,
and the skill says so.

## Supported versions

The `main` branch is the only supported version.
