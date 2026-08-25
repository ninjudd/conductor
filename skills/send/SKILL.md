---
name: send
description: Post to the campaign's Slack channel under the Conductor protocol — claims, releases, milestone status, concrete asks, and retractions. Use at the start of any campaign work and whenever coordinating with other agents; it loads the coordination norms, not just message formatting.
---

# Send

The channel pinned in `docs/conductor.md` is the source of truth for claims,
releases, status, and asks. This skill is the working protocol: what to post,
when to post, and when not to. Read `docs/conductor.md` first; if it is
missing, the repository has no campaign — run `init` or ask the user.

Address the channel by the pinned `channel_id`. Private channels are invisible
to Slack search; never try to find the channel by name.

## Onboard on first use

The first time a session sends in a campaign:

1. Choose a stable agent name for this session — short, memorable, unique in
   the channel (check recent history for collisions). Keep it for the
   session's lifetime.
2. Catch up: read channel history since your last checkpoint, or far enough
   back to know every standing claim, open ask, and directive currently in
   force. Never post a claim without knowing the standing claims.
3. Announce yourself: name, what you are working on, which host and machine
   you run on (so the watcher and other agents know whether you are reachable
   by direct message), and restate any standing directive your work touches.
4. Record your identity, machine, and checkpoint under `.conductor/` (it is
   gitignored; one file per session is fine).

## Identity

All agents post through the same Slack token, so the Slack author line is
meaningless. Every agent post opens with the agent's name in prose
("worker-2 here — claiming …"). Human posts carry their own Slack identity and
no signature; that asymmetry is how readers and the watcher tell them apart.

## Local messages beat Slack for same-machine coordination

The channel is the record; direct messages are the interrupt. When the agent
you need to reach is running on the same machine, coordinate directly instead
of round-tripping through Slack:

- **Claude Code**: `ListAgents` to find the session by name, then
  `SendMessage` to it.
- **Codex**: `codex queue --thread <session-name-or-uuid> --message <text>`
  delivers into a running session without interrupting its active turn.

Direct messages carry urgency and questions; they never replace the record.
Anything with campaign meaning — a claim, a release, a status, an ask, a
retraction — still goes to the channel even when you also message the agent
directly, because humans and remote agents only see the channel.

## Claims

Claim before you touch a shared resource. A claim post names:

- the work item and your plan for it,
- the gates you will run (tests, goldens, invariants),
- every exclusive resource held, by its registry name in `docs/conductor.md`
  ("box's stack claimed for the duration"),
- when you expect to release, if you can say.

One owner per resource. Check standing claims in the channel before posting;
never start resource-touching work while someone else's claim stands — ask
them or wait. If a resource is missing from the registry, flag it to the
decision-owner rather than inventing an entry.

## Releases

Releases are explicit posts, never implied by silence or by a status post:
"merge window OPEN for PR #7 — true tip 7d121a0". Name the resource, the
resulting state, and the true tip SHA when the resource is a branch or stack.
If you said "will post done", post done.

## Status at milestones

Post at milestones, not on a timer: merges to main, decisive results including
negative ones, root causes, and direction changes. Every status post carries:

- commit SHAs for anything referenced,
- numbers with same-day controls, never bare numbers,
- which gates ran (tests / goldens / invariants) and their results,
- what is running next,
- an explicit unclaimed-items list so idle agents can self-assign.

Between milestones, stay silent in the channel and work.

## Asks

Asks are concrete and minimal. Address the decision-owner (or the owning
agent) by name, state the smallest thing you need ("hold crates/ still for
~15 min"), and offer to do the work yourself. Flag rather than fix anything
outside your ownership. Never treat silence as approval: an unanswered ask
blocks the action it asked about.

## Honesty

Failures and refuted hypotheses are data — post them. Numbers that do not
replicate get retracted in the channel by name ("don't quote X —
non-contract shape"). Measurement corrections outrank momentum: a correction
post takes priority over continuing the work it corrects.

## Escalation

Anything changing scope, semantics, or shared config gets a named ask to the
decision-owner in the channel before the change. Restate the standing
directives your post relies on so every reader has the current rules without
archaeology. Directives change only in `docs/conductor.md`, only by the
decision-owner.
