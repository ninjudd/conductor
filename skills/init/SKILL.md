---
name: init
description: Establish a Conductor campaign in the current repository by creating or adopting a Slack coordination channel and writing the tracked campaign config. Use when the user wants to set up multi-agent coordination over Slack.
---

# Init

Establish one Slack channel as the coordination bus for every agent and human
working this repository's campaign. The channel is the source of truth for
claims, releases, status, and asks — not DMs, not session memory. Init runs
once per campaign; individual sessions onboard through `send`, never here.

## Preconditions

- Slack access through the host's Slack tools (for Claude Code, the Slack MCP
  plugin). If no Slack tools are available, stop and ask the user to connect
  one; do not fall back to another transport.
- A Git repository. The config is tracked so every clone finds the campaign.
- If `docs/conductor.md` already exists, this repository has a campaign. Ask
  whether to reconfigure it before touching anything; never overwrite silently.

## Resolve the channel

Ask the user whether to adopt an existing channel or create a new one; never
guess.

- **Adopt**: the user names a channel or provides an ID. Read the channel to
  confirm access and capture the canonical channel ID.
- **Create**: create a private channel named by the user (suggest
  `#<repo>-campaign` if they have no preference) and capture its ID.

Pin the channel ID in the config. Private channels are invisible to Slack
search, so the tracked ID is the address; agents must address the channel by
ID and never rely on finding it by name.

## Resolve the decision-owner

The decision-owner is the human who owns escalations: anything changing scope,
semantics, or shared configuration goes to them by name. Record their name and
Slack handle. Ask if unknown; never infer a default or assume the current
user.

## Gather standing directives and resources

- **Standing directives** are the campaign's non-negotiable rules (for
  example, "no PR or merge without gates"). Seed them from user input. Agents
  restate the relevant directives in their posts so every reader has the
  current rules without archaeology; the config is where a directive is born
  or amended, and only the decision-owner amends it.
- **The resource registry** names exclusive resources — things only one agent
  may hold at a time: a merge window, a deploy pipeline, a shared stack. Each
  entry is a name and a one-line description. Claims and releases in the
  channel refer to resources by these names.

## Write the config

Write `docs/conductor.md`:

```markdown
# Conductor campaign

One Slack channel is the source of truth for this repository's agent
coordination: claims, releases, status, and asks all live there. See the
Conductor plugin's `send` skill for the working protocol and `watch` for the
watcher.

## Channel

- workspace: <workspace name>
- channel: #<channel-name>
- channel_id: <C…>  <!-- pinned; private channels are not searchable -->

## Decision-owner

- name: <human name>
- slack: @<handle>

Escalate anything changing scope, semantics, or shared config to the
decision-owner by name, in the channel. Silence is never approval.

## Standing directives

- <rule 1>
- <rule 2>

## Resources

One owner per resource. Claim in the channel before touching; release
explicitly.

- <resource-name>: <one-line description>
```

Fill every placeholder from the answers above. Leave sections present but
empty rather than deleting them when the user has no entries yet.

## Ignore local state

Ensure `.conductor/` is listed in the repository's `.gitignore`. It holds
per-machine state — watcher checkpoints, session identities, held claims — and
must never be tracked.

## Announce

Post a bootstrap message to the channel: the campaign is live, which
repository it covers, where the config lives (`docs/conductor.md`), who the
decision-owner is, and the standing directives verbatim. This is the channel's
first record; every later reader should be able to reconstruct the rules from
it.

Do not commit on the user's behalf unless asked. Report the config path, the
channel ID, and the bootstrap message timestamp, and remind the user that
working sessions start with `send` and the watcher starts with `watch`.
