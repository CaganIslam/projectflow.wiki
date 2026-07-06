# projectflow

A small, opinionated way to run a software project on GitHub — packaged as an
**Agent Skill** so a coding agent can drive it with you in the loop.

## The gist

You don't start from code. For a brand-new idea you don't even start from issues — you
**validate it first**, then work in a tight, gated loop:

0. **Phase 0 — discovery & feasibility** (new / greenfield only): research whether it's
   worth doing, who already does it, and where the gap is → an explicit
   **go / cautious-go / no-go** recorded in `BLUEPRINT.md`. Skipped for small work on an
   existing system.
1. Turn a feature's requirements into labeled issues.
2. See the backlog + priority; you steer.
3. For each issue, the agent **proposes the approach, you approve, then it implements** —
   one at a time.
4. It verifies by **running every runnable check itself** (tests, lint, build) and showing
   the output. A **manual step** is asked for only when something genuinely needs human
   hands or eyes (a UI click, a look / sound judgment).
5. A PR closes the issue; reviewed before merge.
6. At each milestone close, you get asked: *"run a bug hunt?"*

## What makes it tick

- **3-axis labels** — area × priority × type.
- **Issue forms** that force a real spec: Problem / Wanted / Fix / Files / Definition of Done.
- **Milestones as gates** that double as a release dashboard (version, tag, deliverables).
- **Bug-hunt loop** — keep finding bugs until a dry pass; each becomes a tracked issue.
- **Four living docs** — `BLUEPRINT` (the plan + the go/no-go), `ARCHITECTURE` (how it's
  built), `PROGRESS` (what's done), `STACK` (the stack + every external provider and where
  each piece of data goes).
- **Enforced rules** — a `main` ruleset + conventional-commit / PR-title linting.
- **One-shot setup** — `scripts/bootstrap-repo.sh owner/repo` wires it all up.

## Pairs with superpowers (optional)

projectflow decides **what to do and when**. For the **how** of each step it hands off to
the deeper, single-purpose [superpowers](https://github.com/obra/superpowers) skills when
they're installed:

| step | deep skill |
|---|---|
| discovery / planning | `brainstorming`, `writing-plans` |
| implementing | `test-driven-development`, `using-git-worktrees` |
| when something breaks | `systematic-debugging` |
| before "done" | `verification-before-completion` |
| before / during review | `requesting-code-review`, `receiving-code-review` |

Each loop step in `SKILL.md` is marked with its matching `↳ deep skill`. If they aren't
installed, projectflow falls back to its own inline guidance — nothing here depends on them.

## Start

    # the workflow skill
    git clone https://github.com/CaganIslam/projectflow ~/.claude/skills/projectflow

    # (recommended) the deep skills it hands off to
    /plugin install superpowers@claude-plugins-official

    # set up a repo
    scripts/bootstrap-repo.sh <owner>/<repo>

Then invoke `/projectflow`, or just say "let's plan this feature" / "break this into
issues" / "run a bug hunt".

See the [README](https://github.com/CaganIslam/projectflow) and `SKILL.md` for the full
method.
