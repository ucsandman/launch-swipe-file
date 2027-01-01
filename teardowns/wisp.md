# Wisp

## The launch
Wisp 0.1.0 shipped in December 2026 as an open-source inbox for parallel coding agents: one Rust binary per machine running Claude Code, Codex, Antigravity, Pi, and OpenCode in isolated git worktrees, paired peer to peer over Iroh, with a browser UI, a terminal UI, and phone access. The maintainer launched it on Show HN as "Run Claude Code and Codex Across Machines over Iroh P2P." It landed quietly: the Show HN post sat at 1 point with 1 comment days later.
Sources: https://github.com/caesarnine/wisp/blob/v0.1.0/README.md, https://news.ycombinator.com/item?id=50849927, https://www.ayu-sh-kr.com/news/wisp-coding-agent-session-handoff/

## What they did
- Led with the inbox, not the handoff. Sessions sort into Needs you, Ready, Working, and Open, with child agents nested under their parent. The pitch is supervision of many agents at once, and the session transfer is one feature inside it.
  Source: https://github.com/caesarnine/wisp/blob/v0.1.0/README.md
- Made cross-harness messaging native. Every session gets a local MCP bridge scoped to its identity, so Claude Code on a laptop can spawn Codex on a remote box with the uncommitted diff and untracked files attached, and read the reply in the same thread.
  Source: https://github.com/caesarnine/wisp/blob/v0.1.0/README.md
- Moved live sessions, not just code. `wisp drain gpu-box` packs native Claude Code, Codex, or Pi session state with a BLAKE3-verified git delta of branch, staged and unstaged edits, and untracked files, so work continues on the paired machine before the laptop closes.
  Sources: https://github.com/caesarnine/wisp/blob/v0.1.0/README.md, https://www.ayu-sh-kr.com/news/wisp-coding-agent-session-handoff/
- Removed the account and the proxy. Each machine runs the agent's own CLI with the sign-in or API key already configured there. No accounts, no API proxy, dual MIT or Apache-2.0 license, prebuilt macOS and Linux binaries with SHA-256 verification.
  Source: https://github.com/caesarnine/wisp/blob/v0.1.0/README.md
- Published the honesty table. The supported-agents matrix states plainly which harnesses get native session transfer (Claude Code, Codex, Pi) and which fall back to transcript plus git diff (Antigravity, OpenCode). The limitation is in the README, not discovered after install.
  Source: https://github.com/caesarnine/wisp/blob/v0.1.0/README.md

## What worked
- The transfer primitive is real. Native session state plus uncommitted edits moving between machines is the exact failure mode of closing a laptop mid-task, and Wisp ships it in 0.1.0 rather than promising it.
  Sources: https://github.com/caesarnine/wisp/blob/v0.1.0/README.md, https://www.ayu-sh-kr.com/news/wisp-coding-agent-session-handoff/
- Bring your own subscription removes the pricing fight. Wisp never touches model billing, so there is no markup to defend and no second subscription to justify.
  Source: https://github.com/caesarnine/wisp/blob/v0.1.0/README.md
- Local-first is checkable. SQLite per machine, Ed25519 pairing, end-to-end TLS 1.3 for phone access, instant peer revocation. The privacy claim is architecture, not policy copy.
  Source: https://github.com/caesarnine/wisp/blob/v0.1.0/README.md

## What did not work
- The launch channel underperformed the product. A 0.1.0 with this much surface got 1 point on Show HN. The title led with the transport (Iroh P2P), which is the least interesting part to anyone who has lost a session to a closed laptop.
  Source: https://news.ycombinator.com/item?id=50849927
- The handoff stays inside Wisp. Sessions move between machines running Wisp, in Wisp's inbox, under Wisp's daemon. If you stop running Wisp, or the next agent is not one of the five supported harnesses, there is no portable bundle of decisions, dead ends, and next steps to carry away. The transcript fallback for Antigravity and OpenCode shows the seam: a transcript is what you get when the native state cannot move.
  Sources: https://github.com/caesarnine/wisp/blob/v0.1.0/README.md, https://www.ayu-sh-kr.com/news/wisp-coding-agent-session-handoff/
- Moving the session is not moving the work state. Running processes do not transfer, so a long test run restarts on the destination. The conversation and diff arrive; the execution context does not.
  Source: https://www.ayu-sh-kr.com/news/wisp-coding-agent-session-handoff/
- Name collision in a crowded field. Multiple unrelated agent tools already ship under the name Wisp, which makes search, word of mouth, and directory listings harder than they need to be at 0.1.0.
  Source: https://github.com/caesarnine/wisp/blob/v0.1.0/README.md

## Takeaways for LegCli
- Wisp validates the problem and sharpens the boundary. It moves a live session between your machines while both run its daemon. LegCli's claim is different and should say so plainly: the next agent keeps your place even when the harness, the machine, or the vendor changes, because the handoff is a bundle you own, not state inside one tool's inbox.
- Steal the honesty table. A supported-harnesses matrix that states exactly what transfers, native state versus transcript versus bundle, builds more trust than a logo wall. LegCli should publish the same table with the bundle contents per harness.
- Do not lead with transport. Wisp's Show HN title sold Iroh and got 1 point. LegCli's hook is the moment of loss: your agent hits the limit, the next one keeps your place. Keep the mechanism in the second paragraph.
- The transcript fallback is the wedge. When native state cannot move, every tool falls back to handing the next agent a transcript to reread. LegCli can name that cost directly: a transcript is homework, a handoff bundle is a briefing. Decisions, ruled-out approaches, and ranked next steps, ready to load.
- Price against the daemon model. Wisp is free and open source, which sets the anchor for session moving at zero. The $79 one-time price has to buy the thing Wisp does not do: continuity that survives leaving the tool, with the 30-day guarantee covering the bet. Say that in one sentence wherever Wisp-style tools are compared.
