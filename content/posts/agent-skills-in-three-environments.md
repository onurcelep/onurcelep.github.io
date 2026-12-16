+++
title = "Loading the same agent skills in local sessions, cloud sessions and CI"
date = 2026-12-16
description = "A coding agent on a laptop, in a hosted cloud session and in a GitHub Actions job loads its plugins in three different ways. Notes on getting the same skills into all three from one repository, and on what went wrong without an error."
keywords = ["claude code plugins", "claude code cloud sessions", "claude code github action", "sessionstart hook", "reusable workflows", "agent skills", "ai agents multiple repositories"]
tags = ["ai", "ci-cd", "platform-engineering", "github-actions", "developer-tooling"]
draft = false
+++

I keep the instructions my coding agents work from in one place. They are
skills: short files such as "how a release is done here" or "what to check
when an agent run did nothing". They live in one public repository,
[plasmid](https://github.com/onurcelep/plasmid), packaged as a plugin for
Claude Code.

I use the agent in three places: in a terminal on my machine, in hosted
cloud sessions, and in GitHub Actions, where it answers issues and reviews
pull requests. I assumed that naming the plugin in a repository's settings
would be enough for all three. It only worked on my machine.

These are my notes on the other two.

## Where it worked and where it did not

A repository can list a plugin in `.claude/settings.json`. On my machine
that works: the session reads the file and installs the plugin.

A cloud session reads the same file and installs nothing. The session
starts normally and the agent does its work. It just does not have the
skills, and nothing tells you.

A GitHub Actions job is different again. The runner is empty, and the
plugin is there only if the workflow installs it.

## Cloud sessions

A cloud session ignores the plugin entries in the settings file, but it
does run the hooks defined in it. So I let a hook do the install:

```bash
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
{
  claude plugin marketplace add onurcelep/plasmid
  claude plugin marketplace update plasmid
  claude plugin uninstall factory@plasmid
  claude plugin install factory@plasmid
} >/tmp/factory-cloud-plugins.log 2>&1
exit 0
```

`CLAUDE_CODE_REMOTE` is set in cloud sessions, so on my machine the hook
does nothing. It always exits with 0, because I would rather start a
session without skills than not start it.

The uninstall looks unnecessary. My first version ran `claude plugin
update` in its place, and that was wrong in a way I only found by
testing. A cloud environment keeps its state between sessions, so the
second session already has the plugin. `plugin update` then compares
version numbers. I had changed a skill without raising the version, so
there was nothing to update, and it said so with a success message.

I checked this by putting a marker line into a skill and changing it
between two sessions. With `plugin update` the second session still
showed the old marker. With uninstall and install it showed the new one.
The reinstall takes about three seconds.

## GitHub Actions

My repositories do not contain the agent jobs themselves. Each has a
caller of a few lines, and the job is a reusable workflow in the plasmid
repository:

```yaml
jobs:
  claude-review:
    uses: onurcelep/plasmid/.github/workflows/reusable-claude-code-review.yml@main
    secrets: inherit
```

When I fix the job, every repository has the fix at its next run. A
repository can stay on an older version by writing a tag where it says
`main`.

That left one gap. The job installs the plugin from a git URL, and the
action does not accept a URL with a branch or tag in it. A repository
pinned to an old version of the job would still get today's skills.

The action does accept a folder on the runner. So the workflow checks out
its own repository, at the commit it was called at, and installs the
plugin from that folder. Finding that commit took a while: a called
workflow only sees the caller's details in the `github` context. Its own
repository and commit are in the run's OIDC token, in the claims
`job_workflow_ref` and `job_workflow_sha`. The steps are in the
[workflow file](https://github.com/onurcelep/plasmid/blob/main/.github/workflows/reusable-claude-code-review.yml).

Now the one reference in the caller decides both the job and the skills.

## What surprised me

None of the problems above produced an error. Two more belong on that
list.

The action refuses to run when the workflow file on a branch differs from
the one on the default branch. That is a sensible protection: a pull
request should not be able to rewrite the job that reviews it. But the
check on that pull request is green, and no review was written. The
workflow posts a comment when this happens, so I see it.

The other is the local install. Cloud sessions and CI install the plugin
fresh each time, so they always run the current skills. A local install
stays at the version it was installed at until someone updates it, and
nothing says that it is behind.

What helped in every case was to look at what had been loaded and not at
whether the run passed. The workflow prints the repository and commit it
installed from. The hook keeps its log.

## What I have not tested

All of this runs in four of my own repositories under one account. I have
not tried a cloud environment that cannot reach GitHub, a second person
triggering the jobs, or a repository that stays on a pinned version for
months. It is Claude Code and GitHub only.

The local install is still updated by hand. I do not have a way to do
that from a repository that I would be comfortable running on someone
else's machine.
