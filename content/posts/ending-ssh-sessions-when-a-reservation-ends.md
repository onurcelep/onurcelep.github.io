+++
title = "Ending ssh sessions when a reservation ends"
date = 2026-12-07
description = "sshd asks who may log in once, at login. This post covers how to end one person's ssh sessions on a shared account when their lab reservation ends, the alternatives considered, and two failures that no error reports."
keywords = ["ssh session termination", "authorizedprincipalscommand", "shared account ssh", "loginctl kill-session", "pam ssh_auth_info_0", "opkssh", "labgrid", "labgrid-bouncer", "device lab access control"]
tags = ["ssh", "security", "infrastructure", "systemd", "labgrid"]
draft = false
+++

In a shared hardware lab a reservation says whose turn it is on a board.
[labgrid](https://labgrid.org/) calls this acquiring a place. I wanted ssh
access to the host a board is wired to (labgrid's exporter host) to follow
the reservation: you get in while you hold the place, and you are out when
you release it.

sshd has a hook for the first half. It has none for the second, and this
post is about that half. The result is
[labgrid-bouncer](https://github.com/Linutronix/labgrid-bouncer), which I
developed at Linutronix, but most of what follows needs only sshd and
systemd.

## The problem: sshd asks once

sshd can run a program at login and let it decide who gets in:
`AuthorizedPrincipalsCommand` for certificates, `AuthorizedKeysCommand`
for keys. An [earlier post](/posts/ssh-certificate-access-to-a-device-lab/)
uses that hook to admit only the holder of a reservation.

**The question is asked once per connection.** After a login is admitted,
nothing checks again. A session stays open after the reservation is gone.
With ssh connection sharing, a client can also keep one connection open
and start new sessions on it without a new login.

So something on the host has to know which sessions belong to whom, and
end them at the right time.

{{< diagram >}}
- title: Place released
  kicker: labgrid coordinator
  desc: A daemon on the host follows every change.
- title: Daemon
  kicker: exporter host
  edge: holder changed
  desc: Looks up the logins it recorded for that person.
- title: sshd connection process
  kicker: one per connection
  edge: TERM
  desc: Ends the shell, commands and forwards.
- title: Session scope
  kicker: systemd
  edge: kill-session
  desc: Ends what detached, such as <code>nohup</code> and <code>tmux</code>.
{{< /diagram >}}

## Scope

The bouncer makes the reservation binding among colleagues, and it leaves
a record of who was admitted, who was refused and whose session was ended.

**It does not stop a determined insider.** An admitted login is an
ordinary login on the host. The tool also believes what the labgrid
coordinator says, and the coordinator does not check who talks to it.

Version 0.1.0 is tested, but it has not run in a lab with real users over
time. What follows comes from tests, not from operation.

## Alternative approaches

These are the other ways I know to get the same result, and why I did not
take them. Each one says whether I ran it or only read about it.

### Short-lived credentials only

Certificates or keys that expire after some hours. Expiry follows the
clock, not the reservation, and sshd does not end an open session when
its certificate expires.

### A script that syncs the holder to a file

This is the approach in my earlier post: a service writes the current
holder to a file, and the program sshd asks reads it. It gates the login.
It does not end sessions, and with polling it lags by the poll interval.

### opkssh

[opkssh](https://github.com/openpubkey/opkssh) gives single sign-on for
ssh without a certificate authority to run. It answers who you are. Its
own policy is a static file, so it does not know who holds a place, and
an expired key does not end a session. It is an alternative to certificates, not to
the gate.

Between the two I chose certificates, mainly for what the host needs at
login. By default opkssh downloads the identity provider's signing keys
at every login, and a failed download denies the login. A cache can
bridge an outage for a limited time and is off by default
([opkssh cache documentation](https://github.com/openpubkey/opkssh/blob/main/docs/cache.md)).
sshd checks a certificate against one static public key on the host. In a
test with the identity provider and the certificate authority both
stopped, a valid certificate was still admitted and its session still
ended on release
([single sign-on](https://github.com/Linutronix/labgrid-bouncer/blob/main/docs/single-sign-on.md)).
The host then depends on the lab's coordinator only, not also on a
provider outside the lab.

The two can be combined. opkssh can ask an external command for the
decision, and a trial with the bouncer as that command worked in a
virtual machine. It is not part of 0.1.0.

### An access platform that owns the connection

Teleport, HashiCorp Boundary and Tailscale SSH put their own service
between client and host. I have not run any of them, so this is from
their documentation. Each can end open sessions when access is revoked:
[Teleport with a lock](https://goteleport.com/docs/identity-governance/locking/),
[Boundary by cancelling the session](https://developer.hashicorp.com/boundary/docs/concepts/domain-model/sessions),
[Tailscale SSH on a policy change](https://tailscale.com/kb/1193/tailscale-ssh).
Each has an API that another system could call.

None of them knows about labgrid, so each needs an integration that turns
a released place into a revocation. Each adds a central service to run.
With Teleport and Boundary, plain `ssh` works through a `ProxyCommand`
that runs their client on every connection and needs a login first. With
Tailscale SSH the client machine has to be in the tailnet. labgrid's
client calls `ssh` itself, and I wanted a host to need nothing but its
own sshd and one daemon.

### A PAM module

PAM's account stage runs after public-key authentication and can refuse
the login. On a shared account it cannot tell who is logging in. This is
from a test on OpenSSH 10.0p2 with two people on one account, shortened:

```
principals-command account=lab keyid=alice serial=101
pam stage=account      account=lab SSH_AUTH_INFO_0=(empty)
pam stage=open_session account=lab SSH_AUTH_INFO_0=publickey ssh-ed25519-cert-v01@openssh.com AAAA...

principals-command account=lab keyid=bob serial=102
pam stage=account      account=lab SSH_AUTH_INFO_0=(empty)
pam stage=open_session account=lab SSH_AUTH_INFO_0=publickey ssh-ed25519-cert-v01@openssh.com AAAA...
```

The account stage sees the same thing for alice and for bob. The session
stage sees the certificate, but by then sshd has accepted the login. The
principals command gets the certificate's key id and serial as arguments
at the point of decision. The OpenSSH 8.0 source has the same order; I
tested 10.0p2 only.

PAM also runs only at login and logout, so ending sessions needs a daemon
either way.

### A separate ssh endpoint that carries only forwards

I built a prototype: an ssh endpoint of its own that carries forwards
only and decides each one by place. It worked with stock labgrid, and a
release cut exactly one forward. But nobody has a shell, and labgrid's
drivers that run commands on the exporter host, such as USB and flashing
tools, stop working.

### A locked login that tells the user why

A refused user sees only "Permission denied". I tested admitting such a
login in a locked form that prints "acquire a place first", and dropped
it. The message does not reach users of the labgrid client. The client's
shared connection stays locked after the place is acquired. And every
refused person appears in sshd's log as an accepted login.

What remained: the host's own sshd asks a check at login, and a daemon on
the same host follows the coordinator and ends sessions.

## Matching a login to its process

On a shared account every session runs as the same unix user, so the user
id says nothing. **The sshd process that serves the connection is the
handle.** sshd starts one process per connection, it lives as long as the
connection, and it runs the check as its child. The check reports its
parent's process id. The daemon reads that process's start time and
records both with the person's name.

On release the daemon sends TERM to that process and its descendants. It
compares the start time first, so a reused process id is never signalled.
Ending the connection's process also closes its forwards and every
session that shares the connection.

sshd asks about a key before the client has proven it holds the key, so a
login is recorded at that first call. The daemon may therefore signal a
connection that never completed its login. It cannot admit one that way.

## Processes that detach

Ending the process tree misses what left the tree: `setsid`, `nohup`, a
terminal multiplexer. Where systemd's login manager tracks logins, these
stay in the login's session scope. So once the tree is gone, the daemon
ends what is left in the scope with `loginctl kill-session`.

**The scope has to be tied to the login as carefully as the process.**
The daemon uses a scope only when logind names the recorded process as
the session's leader, and it checks that again before every signal: some
session ids are handed out again after logind restarts. The scope does
not exist yet when sshd asks at login, so the daemon looks it up at least two
seconds later.

In the tests, leftovers from `setsid`, `nohup` and `tmux` were gone
within a second of the release.

## Two failures that no error reports

`loginctl terminate-session` is documented to kill all processes of a
session. On a session whose leader had already exited, which is the case
here, it returned success and ended nothing. `kill-session` with a signal
works.

sshd has a token, `%C`, that hands the check the connection's addresses
and ports. It would identify a connection directly. It was added in
OpenSSH 9.4. Older versions accept it in the configuration and then fail
every login, so I did not use it.

**Neither failure shows up as an error.** A test has to start a real
login and look at the processes afterwards.

## Failing closed

The daemon keeps its record of logins on disk, so a restart does not
forget them. When enforcing, it admits a login only after the record is
written. If that takes longer than a second or fails, the login is
refused. A restarted daemon would never end a session it has no record
of, and **an admitted session that nobody ends is the worse error**. A
refused login can be tried again at once.

When the coordinator is unreachable, new logins are refused at once. Open
sessions are ended after a grace period, so a short outage does not throw
everyone out. Administrators can be exempted by configuration, and the
exemption keeps working while the coordinator is down.

## Test setup and what is not covered

The tests ran real OpenSSH servers, versions 8.0, 8.2, 8.9, 9.2, 9.6,
9.9 and 10.0, on five distributions, with several people on one shared
account coming from one address, with certificates and with a plain key.
Ending one person's sessions ended exactly those, including a session
with only a forward and two sessions sharing one connection. The others
kept running.

Not covered:

- processes started under the per-user service manager, for example with
  `systemd-run --user`;
- anything started on the board itself;
- logins that sshd admits without asking, such as passwords and keys in
  an account's `authorized_keys`.

The [limits page](https://github.com/Linutronix/labgrid-bouncer/blob/main/docs/limits.md)
has the full list, and the
[design document](https://github.com/Linutronix/labgrid-bouncer/blob/main/docs/design.md)
has the details behind each section here.

## Beyond labgrid

One part of this knows labgrid: the one that reads who holds which place.
Matching a login to its process, ending the session scope and the rules
for failing need only sshd and systemd. They would apply to any state
outside the host that decides who may be logged in. I have built it for
labgrid only.

If you find a case where a session survives a release, please open an
[issue](https://github.com/Linutronix/labgrid-bouncer/issues).
