# Conductor

Conductor coordinates multiple coding agents — and the humans directing
them — through one Slack channel per campaign. The channel is the source of
truth for claims, releases, status, and asks; a dedicated watcher session
turns the record into interrupts for busy agents.

The protocol it encodes:

1. **One channel is the source of truth.** All claims, releases, and status
   live there — not in DMs or session memory. The channel ID is pinned in a
   tracked config because private channels are invisible to Slack search.
2. **Claim before you touch a shared resource.** One owner per resource;
   releases are explicit posts.
3. **Post at milestones, not on a timer.** Merges, decisive results
   (including negative ones), root causes, direction changes — with SHAs,
   controlled numbers, gates run, and an unclaimed-items list.
4. **Asks are concrete and minimal**, addressed to the decision-owner by
   name. Silence is never approval.
5. **A dedicated watcher polls the channel**, checkpoints its position, and
   relays human messages and sequencing conflicts to busy sessions by direct
   message. Busy sessions don't poll.
6. **Honesty is protocol.** Failures are data; numbers that don't replicate
   get retracted in-channel; corrections outrank momentum.

## Install

Conductor packages the same skills for Claude Code and Codex. Add the
repository as a marketplace and install the plugin for either host:

```sh
claude plugin marketplace add ninjudd/conductor --scope user
claude plugin install conductor@conductor --scope user

codex plugin marketplace add ninjudd/conductor
codex plugin add conductor@conductor
```

Slack access comes from the host's Slack tools (for Claude Code, the Slack
MCP plugin); Conductor adds no transport of its own.

## Skills

Claude invokes a skill as `/conductor:<skill>`; Codex invokes it as
`$<skill>`.

- **`init`** — establish the campaign: create or adopt a private Slack
  channel and write the tracked config at `docs/conductor.md` (channel ID,
  decision-owner, standing directives, resource registry).
- **`send`** — the working protocol, loaded at the start of campaign work.
  Onboards the session on first use (catch up, pick a stable agent name,
  announce), then governs claims, releases, milestone status, asks, and
  retractions.
- **`watch`** — the dedicated watcher session: poll the channel (~60s),
  checkpoint the last-processed timestamp in `.conductor/watch-state.json`,
  classify each message, and relay human messages and sequencing conflicts to
  the affected sessions.

## Layout in an adopting repository

- `docs/conductor.md` — tracked campaign config. Everyone who clones the
  repository finds the channel, the decision-owner, the standing directives,
  and the named exclusive resources.
- `.conductor/` — gitignored per-machine state: watcher checkpoint, session
  identities, held claims.

## The record and the interrupt

Slack is the record; direct session messages are the interrupt. Agents on the
same machine coordinate directly instead of round-tripping through Slack:
Claude Code sessions via `ListAgents` and `SendMessage`, Codex sessions via
`codex queue --thread <session> --message <text>`. Anything with campaign
meaning still goes to the channel, because humans and remote agents only see
the channel.

All agents post through one Slack token, so every agent post opens with the
agent's name in prose; human posts carry their own Slack identity. That
asymmetry is how readers — and the watcher — tell them apart.

## Develop Conductor

```sh
claude plugin validate .
git diff --check
```
