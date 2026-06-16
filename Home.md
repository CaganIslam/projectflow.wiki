# projectflow

A small, opinionated way to run a software project on GitHub — packaged as an
**Agent Skill** so a coding agent can drive it with you in the loop.

## The gist

You don't start from code. You start from **requirements → issues**, then work them
one at a time:

1. Turn a feature's requirements into labeled issues.
2. See the backlog + priority; you steer.
3. For each issue, the agent **proposes the approach, you approve, then it implements**.
4. It verifies with **automated tests** and gives you **manual test steps** to run yourself.
5. A PR closes the issue; reviewed before merge.
6. At each milestone close, you get asked: *"run a bug hunt?"*

## What makes it tick

- **3-axis labels** — area × priority × type.
- **Issue forms** that force a real spec: Problem / Wanted / Fix / Files / Definition of Done.
- **Milestones as gates** that double as a release dashboard (version, tag, deliverables).
- **Bug-hunt loop** — keep finding bugs until a dry pass; each becomes a tracked issue.
- **Living docs** — `BLUEPRINT` (the plan), `ARCHITECTURE` (how it's built), `PROGRESS` (what's done).
- **Enforced rules** — a `main` ruleset + conventional-commit / PR-title linting.
- **One-shot setup** — `scripts/bootstrap-repo.sh owner/repo` wires it all up.

## Start

    git clone https://github.com/CaganIslam/projectflow ~/.claude/skills/projectflow
    scripts/bootstrap-repo.sh <owner>/<repo>

Then invoke `/projectflow`, or just say "let's plan this feature" / "break this into
issues" / "run a bug hunt".

See the [README](https://github.com/CaganIslam/projectflow) and `SKILL.md` for the
full method.
