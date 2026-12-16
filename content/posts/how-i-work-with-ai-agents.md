+++
title = "One AI setup for every repo: how I work with coding agents"
date = 2026-07-08
description = "The concrete setup behind my AI-assisted development: local sessions, cloud sessions, and CI agents sharing one set of committed rules and memory, and how it is kept the same across repos from one shared repository (plasmid)."
keywords = ["ai development workflow", "claude code setup", "ai coding agents", "claude github action", "ai pair programming workflow", "platform engineering ai", "llm development setup", "repo memory agents"]
tags = ["ai", "platform-engineering", "developer-tooling", "workflow"]
draft = false
+++

I write software with AI agents in three places: a terminal session while
I work, cloud sessions I fire off and forget, and agents that live in my
repos' CI. All three follow the same committed rules, read the same
committed memory, and hand everything to me as a pull request that I
merge. This post is a tour of that setup: what each piece is for, what
actually changed in how I work, and why keeping it consistent across
repositories led to one shared repository that all of them use
([plasmid](https://github.com/onurcelep/plasmid)).

The reliability chapter, the day this pipeline failed silently and what
that taught me, is its own post:
[The green check that did nothing]({{< relref "ai-agents-in-ci-silent-failures" >}}).

Here is the whole loop, from a task to a merge:

{{< diagram >}}
- title: You specify the work
  kicker: GitHub issue · cloud task · local session
  desc: A paragraph is often enough. Well-scoped work goes to an agent; anything with real unknowns stays a local session where you're in the loop.
- title: An agent does it
  kicker: reads <code>CLAUDE.md</code> + <code>docs/memory/</code>
  edge: same committed rules, same memory
  desc: Local, cloud, and CI agents all follow the repo's contract and its accumulated fact files. Machine state carries nothing; the repo carries everything.
- title: You open the pull request
  kicker: from a prefilled "Create PR" link
  edge: agent pushes a <code>claude/</code> branch
  desc: The agent can't open the PR itself; it posts a prefilled link and you click it. The branch ruleset requires a PR for everything, so nothing reaches <code>main</code> unreviewed.
- title: A strong model reviews it
  kicker: automatic, once per PR
  edge: bugs + rule compliance
  desc: Every PR arrives pre-reviewed before you look at it, flagging the obvious and the subtle.
- title: You merge
  kicker: the one rule that never bends
  edge: human only
  desc: New learnings append to <code>docs/memory/</code> in the same PR, so the next agent starts ahead.
{{< /diagram >}}

## The three surfaces

**Local sessions** are where real pair work happens: a CLI agent
([Claude Code](https://claude.com/claude-code)) with full access to the
working tree, the browser, and my tools. I use it for anything with
unknowns: debugging, design, verification that needs eyes. It can drive
a headless Chrome to check its own frontend work instead of asking me to
look.

**Cloud sessions** run the same agent on a hosted machine, detached from
my laptop. I use them for well-scoped tasks I can describe in a
paragraph, often filed from a phone. They push branches under my account
and the result is a PR waiting when I'm back.

**CI agents** live in GitHub Actions, in every repo. Two agent workflows,
plus a smoke test that proves they work:

- An **interactive responder**. I open an issue describing a change and
  tag `@claude`; an agent checks out the repo, does the work, pushes a
  `claude/` branch, and posts a "create PR" link. It cannot touch `main`:
  a branch ruleset requires a pull request for everything, and the
  agent holds no bypass.
- An **automatic reviewer**. Every PR, mine or an agent's, gets one
  review from a strong model before I look at it, checking both bugs and
  compliance with the repo's rules. It has caught real bugs in code that
  another agent wrote the same day.
- A **smoke test**. A third workflow runs the agent once a week with a
  trivial prompt and reads the run's own record: did it take a turn, did
  it cost anything, did it report an error. If the run did nothing, the
  workflow opens an issue. It checks that the agent actually ran, not
  that the check is green.

A human merges everything, everywhere. That is the one rule that never
bends, and it is enforced by branch protection rather than by trust.

## The pieces that make agents useful

The agents themselves are a commodity; the leverage is in what they're
given to work with. Four things, all committed to the repo:

**A contract: `CLAUDE.md`.** Every repo carries one file stating how work
ships here: branch-and-PR discipline, what a merge triggers, project
hard rules, domain gotchas. Local, cloud, and CI agents all read it. Mine
are layered: a standard block shared by all repos, and a `## Project`
section the repo owns forever. More on that split below.

**Committed memory: `docs/memory/`.** An index plus one small fact file
per hard-won lesson ("this service worker caches aggressively, bump the
version"; "this failure signature means the token, not the code").
Agents read the index before nontrivial work and append new facts in the
same PR as the fix. Because it's in the repo, a cloud agent on a fresh
machine knows what my laptop session learned last week. Machine state
carries nothing; the repo carries everything.

**Process skills.** Reusable playbooks (debugging discipline, review
checklists, release flow, incident response for the agents themselves)
packaged as one plugin in one repository. CI jobs and cloud sessions
install it fresh every time, so a changed skill is there at the next run.
A local install is updated per machine.

**Model routing.** Not every task deserves the expensive model. Cheap
models transcribe fully-specified plans, mid-tier models handle judgment
and fixes and the interactive responder (turn-capped as a circuit
breaker), and the strongest models do research, design, and the
once-per-PR review, where depth pays. The routing policy is itself a
skill, so every agent knows it.

## What actually changed

The honest version, not the demo version:

- **Small, well-specified work leaves my plate entirely.** "Add the
  Firefox store link to the README" is an issue I file in thirty
  seconds; a reviewed PR exists minutes later. The bar for delegation is
  "can I specify it in a paragraph"; anything with real unknowns stays
  in a local session where I'm in the loop.
- **Review is no longer something I schedule.** Every PR arrives
  pre-reviewed. I still read the diff, but I read it after a strong
  model already flagged the obvious and the subtle. As a solo
  consultant, that's the closest thing to a second pair of senior eyes
  on everything.
- **Knowledge stops evaporating.** The memory convention sounds trivial
  and is the piece I'd defend hardest. Sessions end, context windows
  fill, machines differ, but the fact files accumulate, and every agent
  type reads them.
- **I merge more and type less.** My recurring interaction with most
  changes is reading a diff and clicking merge. The judgment work, what
  to build, whether it's right, whether it ships, stays mine.

## Keeping it the same across repositories

All of the above is roughly ten files of configuration per repository:
three workflows with the right permissions and model pins, settings
wiring for the plugin, the CLAUDE.md contract, the memory index, a
secret, an app installation, a branch ruleset. The first repo, you write
by hand. The second repo, you copy from the first, and now you have
drift. The third repo, the copies disagree in ways nobody notices,
because misconfigured agent pipelines don't fail loudly; they
[fail silently]({{< relref "ai-agents-in-ci-silent-failures" >}}).

I've spent years building internal platforms and CI at scale, and this
is the same problem shape: shared configuration that must stay
consistent across many consumers, evolve centrally, and never destroy
local customization. So it got the same treatment, as a public repo:

- **One command sets up a repo**, new or existing. Existing content is
  never overwritten: the shared block in CLAUDE.md sits between markers,
  and everything outside the markers belongs to the repo. Setup ends
  with a mandatory smoke test: file a trivial issue, watch the full
  issue → branch → PR → review loop complete once. A pipeline that has
  never completed one loop is not set up.
- **The agent jobs are called, not copied.** A repo's workflow files are
  a few lines each: when to run, which permissions, and a reference to
  the job in the shared repo. A fix to a job reaches every repo at its
  next run, with nothing to merge. A repo that wants to hold back names
  a tag in that reference.
- **Skills come from the same place** and are installed at the start of a
  CI run or a cloud session, from the same commit as the job.
- **A few files are still copied:** the settings, the short workflow
  callers and the shared block in CLAUDE.md. Each repo records the
  version its copies came from. When the templates change, a workflow
  finds the repos that are behind and opens an update pull request in
  each. I merge it.
- **The standard audits itself weekly.** A scheduled agent researches
  what changed upstream (the action's inputs, the model lineup, new
  platform capabilities) and opens one small, referenced PR when the
  templates have fallen behind. Ideas that would restructure the
  setup never ship as code; they're filed as proposals for me to
  judge. The setup stays current without me watching release notes.
- **A validation suite guards the whole thing**, and the repo dogfoods
  its own templates, so the standard can't silently drift from what it
  stamps.

None of the mechanism is exotic. It composes official Claude Code
features (the GitHub Action, plugins, skills, CLAUDE.md). Plenty of
public templates wire up something similar. What I wanted, and couldn't
fork from anywhere, was the *platform* semantics: versioned, validated,
propagated, with ownership boundaries that survive updates. That's
[plasmid](https://github.com/onurcelep/plasmid): opinionated,
maintained, and forkable (one script repoints it at your own GitHub
user, and the reasoning behind every default is written down).

## The costs, honestly

- **It runs on a subscription**, and heavy agent use consumes it. Model
  routing exists precisely because sending everything to the strongest
  model is neither necessary nor cheap.
- **Reviews take minutes, not seconds.** A thorough model review of a
  large diff runs 10+ minutes. Worth it once per PR; you wouldn't want
  it per keystroke.
- **It's a single-vendor bet.** I consolidated on one ecosystem
  deliberately: the integration surface (action + plugins + skills +
  memory conventions) is where the value lives, and splitting it across
  vendors would halve the leverage. The committed artifacts (rules,
  memory, workflows) are plain text and would port.
- **The reliability work is real.** Agents in CI fail in ways dashboards
  don't show, and the guardrails for that had to be earned.
  [That story is part two]({{< relref "ai-agents-in-ci-silent-failures" >}}).

## Where to start

Not with the shared repository. Start with one repo: a `CLAUDE.md` that states how
work ships, the two agent workflows, branch protection, and the smoke
test. Live with it for a week; let the review gate and the memory
convention prove themselves. A shared repository only makes sense when
the second and third repo make you copy files. When that day comes:
[github.com/onurcelep/plasmid](https://github.com/onurcelep/plasmid).
