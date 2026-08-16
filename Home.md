# projectflow

A way to run a software project with a coding agent, with you in the loop. Packaged
as an Agent Skill, so the agent follows it without being reminded.

This page is about **what using it feels like**. The method itself lives in the repo:
[`SKILL.md`](https://github.com/CaganIslam/projectflow/blob/main/SKILL.md) for the
loop, [`docs/DISCOVERY-PIPELINE.md`](https://github.com/CaganIslam/projectflow/blob/main/docs/DISCOVERY-PIPELINE.md)
for the pipeline.

## Install

    git clone https://github.com/CaganIslam/projectflow ~/.claude/skills/projectflow

Optional but recommended, the deeper skills each step hands off to:

    /plugin install superpowers@claude-plugins-official

## When you have a new idea

Say it in a sentence. The agent doesn't start coding and doesn't start writing
issues. It announces a pipeline and works through it with you, stopping at every
phase for your word.

What you'll actually be asked, in order:

1. **Questions about the problem.** In small batches, and it won't move on from a
   batch it hasn't understood. The last batch is the important one: *what would make
   this not worth doing?* You answer that before any research exists, so the bar
   can't quietly move later.
2. **Short or deep research?** Short is one pass by the agent. Deep fans out across
   parallel lanes: market, competitors, what users actually say, prior art, business
   model, risk. It asks rather than guessing, because deep costs real money.
3. **Nothing.** It researches, then a fresh set of agents tries to *refute* what the
   first set wrote, then panels attack the idea from different angles. You get a
   **go, cautious-go, or no-go** with reasoning. A no-go here is a win: it cost days
   instead of months.
4. **What must never change.** A short charter: three to five things that stay true
   whatever happens later. Everything downstream gets checked against it.
5. **What gets built.** Every screen and every feature, with acceptance criteria.
6. **How it gets built.** The cross-cutting technical decisions, and explicitly the
   ones deliberately left open for later.
7. **The plan.** A drafted backlog: issues, milestones, what blocks what. Nothing is
   created on GitHub until you approve it.

Then the pipeline is over and the loop below takes over.

For a bugfix or a small change to something you already understand, none of this
runs. The agent says it's skipping and why.

## When you're working normally

The agent shows you the open issues and the order it would tackle them. You steer.

Then, one issue at a time:

- It **explains the issue in plain language** and names the approach it would take.
  Then it waits. It won't touch a file before you say go.
- It implements, staying inside that issue. No tidying up code it happened to read.
- It **verifies and shows you the output**. Tests, lint, build, whatever runs. It
  never says "done" without the evidence in the same message.
- If something genuinely needs your eyes (a UI click, does this look right), you get
  numbered steps. If nothing does, it says so.
- A PR closes the issue. `PROGRESS.md` records what happened, so the next session
  doesn't start from zero.

At each milestone close it offers a bug hunt, and keeps hunting until two rounds in a
row turn up nothing new. Every bug it finds becomes a tracked issue rather than a
quiet fix.

## What you decide, and what it decides

**You:** whether to proceed at each pipeline gate, which approach to take on an
issue, priorities, and anything that needs taste or judgment.

**It:** everything runnable, and every decision small enough to live inside one
issue's own files.

The dividing line is deliberate. Decisions get made at the last responsible moment,
with the code in front of whoever is making them, instead of being guessed at
weeks earlier.

## Four files that keep the context

`BLUEPRINT.md` the plan. `ARCHITECTURE.md` how it's built and the rules to follow.
`PROGRESS.md` what's been done. `STACK.md` every external service and what data
reaches it.

They're committed, so the method travels with the repo rather than living in one
machine's chat history.

## Set up a repo

    scripts/bootstrap-repo.sh <owner>/<repo>

Labels, milestones, issue and PR templates, branch rules, and the four docs. Safe to
re-run.

---

[Repo](https://github.com/CaganIslam/projectflow) · MIT
