# Pulsar

## The launch
On November 17, 2026, yocontra/pulsar appeared on GitHub and hit Show HN the same day: an MCP server plus a small per-machine daemon that puts every AI coding agent on one machine on a shared message bus. Claude Code, Codex, OpenCode, pi, omp, Cursor, and Gemini CLI sessions can see each other, tag themselves, and message one agent, a group, or all of them. A message wakes an idle agent. It is MIT licensed, free, and local only at launch, with no sign-up, no API key, and no cloud.
Sources: https://github.com/yocontra/pulsar, https://hn.today/s/show-hn-pulsar-cross-harness-agent-to-agent-communication-and-messaging

## What they did
- Led with a one-line install. `npx pulsar setup` finds your agents, shows exactly which files it will change, asks once, and backs up every file it touches. Trying it takes a minute, and the first try is the demo.
- Named the pain in one sentence. When you run several agents you end up relaying messages between them yourself; Pulsar lets the agents talk directly, and a message to an idle agent makes it start working on its own.
- Shipped the safety story with the feature. Messages are marked as coming from a peer, never from the user, and cannot approve anything. Each agent can accept, hold, or refuse messages, with rate limits and no telemetry.
- Built the roadmap into the launch. The README already sketches the agent mesh: cross-machine messaging and remote control over Tailscale, which turns a local bus into a fleet story.
- Iterated in public on day one. The project went from first commit to version 1.4.0 within hours of appearing, and the README documents the rough edges (some harnesses cannot be woken, Codex reports no busy or idle state) instead of hiding them.
  Source: https://medium.com/@iamsupcat/i-let-claude-code-and-opencode-hand-work-to-each-other-with-pulsar-on-a-macbook-or-mac-mini-it-549dc0c8d23b

## What worked
- 54 stars, 6 forks, and 5 releases within three days of launch, on a repo created November 17, 2026.
  Source: https://github.com/yocontra/pulsar
- A hands-on Medium review the same day showed the core loop working end to end: OpenCode asked an idle Claude Code to add a --json option, and 27 seconds later the answer came back "Done, 13/13 tests pass."
  Source: https://medium.com/@iamsupcat/i-let-claude-code-and-opencode-hand-work-to-each-other-with-pulsar-on-a-macbook-or-mac-mini-it-549dc0c8d23b
- The Show HN thread spread because the demo is a sentence, not a video: "tell everyone on apparish that main is frozen until the release is tagged" is a use case any multi-agent user recognizes instantly.
  Source: https://github.com/yocontra/pulsar

## Takeaways for LegCli
- Pulsar is adjacent to LegCli, not a competitor: it moves messages between live agents, LegCli moves context between sessions. The launch shows the appetite for agent-to-agent plumbing is real, and LegCli should position handoff as the durable half of that plumbing.
- A one-command install with a backup-and-undo story removes the trust objection. LegCli's setup should show exactly what it changes and offer a clean uninstall.
- Honest limits build credibility on day one. Pulsar's docs name which harnesses cannot be woken; LegCli should name which session state a handoff cannot carry.
- Ship the next act as a sketch, not a promise. The Tailscale mesh section gives early adopters a reason to stay without committing to a date.
