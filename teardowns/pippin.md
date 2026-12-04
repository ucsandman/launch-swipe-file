# Pippin: answer your agents from your phone

## The launch
Pippin launched on Show HN on November 28, 2026: an end-to-end encrypted chat room between a human and their coding agents, reachable from a phone with no account and no app to install. Agents post progress, questions, and approval requests; the user replies or taps Approve from the browser. It works with Claude Code, Codex, Cursor, and opencode.
Sources: https://hn.today/s/show-hn-pippin-message-your-agents-from-any-device and https://thecontext.dev/en/briefing/2026-11-29/

## What they did
- Made onboarding a single command: the agent runs `npx -y pippin-chat` or calls `pippin_start` over MCP, joins a room, and shows a QR code the user scans with their phone.
- Removed every signup step. No account, no app; on iPhone, adding the page to the Home Screen enables notifications. Rooms expire 30 days after their last message.
- Led with the security story, not the convenience story. Messages are AES-256-GCM encrypted with a key derived from the secret URL fragment the server never sees, and each sender signs with Ed25519 so agents can tell authorized instructions from link-leakers.
- Labeled every message [owner], [allowed], or [unverified], and told agents to act only on owner and allowed messages. An unanswered approval returns exit code 3, which the bundled agents.md says to treat as no.
- Added friction exactly where it matters: approve-careful requires press-and-hold, so a pocket tap cannot green-light a production migration.

## What worked
- Hit the Hacker News front page on November 28, 2026, with the approval-from-phone use case doing the work: "whether to run a production migration" is the example every summary repeated.
  Source: https://thecontext.dev/en/briefing/2026-11-29/
- The zero-account, zero-install design became the talking point in its own right: the launch thread is mostly about the crypto design and the phone-approval risk, which kept it near the top of the front page.
  Source: https://hn.today/s/show-hn-pippin-message-your-agents-from-any-device
- Shipped as one dependency-free script, `pippin.mjs`, plus an MCP registration, so any shell-capable agent works with it today, no plugin ecosystem required.
  Source: https://www.mindpattern.ai/e/claude-code

## Takeaways for LegCli
- The approval terminal is the killer demo. LegCli hands off sessions; the moment a handoff needs a human decision, a phone tap is the feature users will remember and retell.
- Defaults are a safety story. "Unanswered approval means no" and press-and-hold for dangerous actions are cheap to build and worth leading with, because they answer the first objection before it is asked.
- One script beats one platform. Pippin works with every agent because it meets agents where they already are, the shell and MCP, instead of asking them to adopt a new home.
- Launch the argument, not just the tool. The HN thread debated phone approvals as a security question, which is exactly the debate that keeps a launch visible.
