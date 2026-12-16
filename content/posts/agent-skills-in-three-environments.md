+++
title = "Loading the same agent skills in local sessions, cloud sessions and CI"
date = 2026-12-16
description = "A coding agent runs on a laptop, in a hosted cloud session and in a GitHub Actions job. Each of the three loads plugins and skills in a different way. This post covers what a repository has to carry so that all three get the same skills, how a change reaches each of them, and four behaviours that no error reports."
keywords = ["claude code plugins", "claude code cloud sessions", "claude code github action", "sessionstart hook", "reusable workflows", "plugin marketplace pin", "agent skills", "ai agents multiple repositories"]
tags = ["ai", "ci-cd", "platform-engineering", "github-actions", "developer-tooling"]
draft = false
+++

I use coding agents in three places: a terminal session on my machine, a
hosted cloud session, and jobs in GitHub Actions that answer issues and
review pull requests. The agents work from skills, which are short
instruction files for one kind of task, such as how a release is done in
my repositories or how to diagnose a failed agent run. The skills are
packaged as one plugin in a public repository.

I wanted all three places to load that plugin in every repository,
without a setup step per repository or per account. This post is about
what that took. The result is
[plasmid](https://github.com/onurcelep/plasmid), but most of what follows
applies to any plugin used with Claude Code and GitHub Actions.

An [earlier post]({{< relref "how-i-work-with-ai-agents" >}}) describes
the setup as a whole. This one covers only how the skills get there.

## The problem: no single file reaches all three

A repository can name a plugin in its `.claude/settings.json`: where the
plugin's marketplace lives, and that the plugin is enabled. A local
session reads that and installs the plugin.

**The other two places do not act on those entries.** A cloud session
starts without the plugin. A GitHub Actions job starts from an empty
runner and installs only what the workflow tells it to.

So each place needs its own way in, and the question for each is the
same: who installs the plugin, and from which version.

| Place | What installs the plugin | A skill change arrives |
|---|---|---|
| Local session | The entries in the repository's settings file | When the plugin is updated on that machine |
| Cloud session | A hook in the same settings file | At the next session |
| GitHub Actions job | The workflow | At the next run |

## Cloud sessions: the hook runs, the plugin entries do not

A cloud session clones the repository and reads its settings file. It
does not install the plugins that file names. **It does run the hooks
that file defines.** A `SessionStart` hook is therefore enough:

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

The first line limits it to cloud sessions, where `CLAUDE_CODE_REMOTE` is
set. A local session leaves the hook at once.

The last line means the hook cannot fail a session. If the marketplace is
unreachable, the session starts without the plugin, and the log says why.

The uninstall before the install is there for a reason that the next
section covers.

## Why the hook reinstalls

A cloud environment keeps state between sessions of the same repository.
The second session finds the plugin already installed by the first one.

My first version of the hook ran `claude plugin update`. It reported
success in every session, and the skills stayed as they were.
**`plugin update` compares version numbers.** A change to a skill that
does not also raise the plugin's version is not an update to it. The
marketplace copy in the environment was current, the installed plugin was
not.

I tested this with a marker in a skill file, changed between sessions
without touching the version. With `plugin update` the second session
still had the first marker. With uninstall followed by install it had
the second, and the two commands together took about three seconds.

The alternative is to raise the version on every skill change. I did not
want that, because in this setup the version means something else: it
tells a repository that its copied files are out of date.

## CI: the plugin and the workflow should be the same commit

In GitHub Actions the repositories do not carry the agent jobs. Each one
has a caller of a few lines, and the job is a reusable workflow in the
plugin's repository:

```yaml
jobs:
  claude-review:
    uses: onurcelep/plasmid/.github/workflows/reusable-claude-code-review.yml@main
    secrets: inherit
```

A fix to the job reaches every repository at its next run, with nothing
to merge. A repository that wants to hold back writes a tag or a commit
in place of `main`.

The job then has to install the plugin. The action takes a list of
marketplaces as git URLs. **It does not accept a URL that names a branch,
tag or commit**, so a repository that pins its caller to last month's
workflow would still get today's skills.

The action does accept a local path. So the reusable workflow finds out
which commit of itself is running, checks that commit out, and passes the
checkout as the marketplace:

```yaml
- name: Find the commit this workflow was called at
  id: self
  run: |
    token=$(curl -sS --fail \
      -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
      "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=self-ref" | jq -r .value)
    payload=$(cut -d. -f2 <<<"$token" | tr '_-' '/+')
    while [ $(( ${#payload} % 4 )) -ne 0 ]; do payload="$payload="; done
    claims=$(base64 -d <<<"$payload")
    echo "repo=$(jq -r '.job_workflow_ref | split("/.github/")[0]' <<<"$claims")" >>"$GITHUB_OUTPUT"
    echo "sha=$(jq -r '.job_workflow_sha' <<<"$claims")" >>"$GITHUB_OUTPUT"
```

A called workflow has no context variable for its own repository and
commit. The `github` context describes the caller. The run's OIDC token
does carry them, as `job_workflow_ref` and `job_workflow_sha`. The job
needs the `id-token: write` permission to request the token, and it only
reads the token's claims.

A checkout step then fetches that repository at that commit, and the
workflow moves it out of the workspace, so the agent does not see it as
part of the repository it is working on.

**One reference in the caller now pins the job and the skills together.**

## What is still copied

Three things stay in each repository as files: the settings file with the
hook, the callers, and a marked block of shared rules in `CLAUDE.md`. They
have to be in the repository, because that is where each place looks for
them.

Copied files go out of date. Each repository records the version its
copies came from. When the templates change, a workflow in the plugin's
repository opens a pull request in every repository that is behind. I
merge those.

So a change travels one of two ways. Skills and job logic are called, and
arrive on their own. Copied files arrive as a pull request. A
repository's own rules and notes are never touched.

## Four behaviours that no error reports

**The plugin entries in a repository's settings file do nothing in a
cloud session.** The session starts and works. It just has no skills.

**`plugin update` succeeds without updating**, as described above.

**The action skips a run when the workflow file on the branch differs
from the default branch.** This protects against a pull request that
rewrites the agent's own job. The check is green and no review was
written. It also applies to a run started by hand from a branch, so a
changed caller cannot be tried out before it is merged.

**A local session does not follow the marketplace by itself.** When I
looked, the plugin on my own machine was three versions behind the one
the cloud sessions and the CI jobs were running.

In all four cases the way to notice is to look at what was loaded, not at
whether the run passed. The workflow now prints the repository and commit
it installed from, and the cloud hook keeps its log.

## Renaming the repository

The plugin's repository was renamed while I wrote this. That changed the
marketplace name in every settings file, and it showed one more thing
about copied files: an update that adds the new entry and keeps the old
one leaves the same plugin enabled twice, from two marketplaces. The
update now removes the plugin's entry under a name the template no longer
uses.

## Test setup and what is not covered

This runs in four of my own repositories, under one account. Each claim
above comes from a session or a run that I started for it:

- cloud sessions on a new environment and on one with saved state, with
  the marker test for both forms of the hook;
- after the rename, a review job and a responder job, each showing the
  plugin installed from the checkout at the called commit, and a cloud
  session showing it installed by the hook;
- an update pull request in each of the four repositories for the copied
  files.

Not covered:

- a cloud environment that cannot reach github.com;
- a second person triggering the jobs, since I am the only user;
- a repository that stays on a pinned version over several releases. The
  pin was tested for one run, not lived with;
- other agents or other code hosts. This is Claude Code and GitHub only.

The plugin on a local machine is still updated by hand. I have not found
a way to do that from the repository that I would want to run on someone
else's machine without asking.
