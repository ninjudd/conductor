---
name: watch
description: Run the dedicated Conductor watcher for a campaign — poll the Slack channel on a fixed cadence, checkpoint the last-processed timestamp, classify new messages, and relay urgent items to busy sessions by direct message. Use when the user asks to start or resume the campaign watcher.
---

# Watch

Busy sessions do not poll. Slack is the record and direct relay is the
interrupt; the watcher is the dedicated session that turns one into the other.
Run this skill in a session that does nothing else.

Read `docs/conductor.md` for the pinned `channel_id`, the decision-owner, and
the resource registry. If the config is missing, there is no campaign to
watch — run `init` or ask the user.

## State

Keep a checkpoint file at `.conductor/watch-state.json`:

```json
{ "channel_id": "C…", "last_ts": "<slack message ts>" }
```

`last_ts` is the timestamp of the last message fully processed. Advance it
only after a message's classification and any relay are complete, so nothing
is double-processed across restarts and nothing is skipped by a crash
mid-batch. On a fresh start with no state file, ask the user where to
baseline: "now" (watch only new traffic) or a timestamp to replay from.

## Loop

Poll the channel roughly every 60 seconds using the host's recurring
facility — in Claude Code, the loop facility with self-pacing; do not
busy-wait or foreground-sleep. Each tick:

1. Read channel messages after `last_ts`, oldest first. Read threads on
   messages you relay so the relay carries full context.
2. Classify each new message: **claim**, **release**, **status**,
   **question/ask**, **conflict**, or **human directive**. Agent posts open
   with an agent name; human posts carry a real Slack identity with no
   signature.
3. Relay what the policy below requires, then advance `last_ts` past the
   message.

Stay silent when nothing needs action — no tick summaries, no "all quiet"
posts, in the channel or to the user.

## Relay policy

Relay by direct session message, never by re-posting into the channel:

- **Claude Code sessions on this machine**: `ListAgents` to find the session
  by the agent name it announced, then `SendMessage` to it.
- **Codex sessions**: `codex queue --thread <session-name-or-uuid>
  --message <text>` delivers without interrupting the session's active turn.
- **Unreachable sessions** (remote, or not found by either mechanism): note
  it once to the user; the channel remains the record the session will catch
  up on.

Relay these:

- **Human messages** — directives, answers to asks, and questions — to every
  session they affect. An answer to an ask goes to the asker; a directive
  goes to everyone it binds.
- **Sequencing conflicts** — two claims on one resource, work announced
  against a standing claim, a release for a resource someone else holds — to
  both parties, naming the conflicting messages by timestamp. Also flag the
  conflict in the channel so the record shows it.

Never relay these:

- An agent's own posts back to it.
- Routine agent statuses and claims that conflict with nothing — sessions
  catch up from the channel when they next send.

Relay verbatim, with the channel timestamp, plus one line of why ("human
directive", "conflicts with worker-2's claim at 1724…"). The watcher never
editorializes, answers on another agent's behalf, or makes campaign decisions;
anything needing judgment goes to the decision-owner as a named ask in the
channel, following the `send` protocol.

## Restarts and stopping

On restart, resume from `last_ts`; the checkpoint discipline above makes the
resume exact. If the state file names a different `channel_id` than the
config, stop and ask — the checkpoint belongs to one channel and must not be
reused across channels. Stop only when the user says to; when stopping, leave
the state file in place so the next watcher resumes cleanly.
