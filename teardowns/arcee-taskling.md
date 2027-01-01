# Arcee Taskling

## The launch
Arcee AI, an open-weight model lab, released Taskling in beta on December 31, 2026: a native desktop app (macOS and Linux, no Windows build) for running several coding agents in parallel, each in its own isolated Git worktree, each potentially on a different model. Launch channel was a single X post, "Introducing Taskling: a native desktop app for running coding agents in parallel," with a free beta download the same day.
Sources: http://aifrontierpost.com/articles/arcee-taskling-parallel-coding-agents-beta-dec31/, https://news.sulat.com/2027/01/01/arcee-taskling/

## What they did
- Named the bottleneck, not the feature list. Arcee's pitch: as models improved, the constraint shifted from hardware and token cost to the team's own attention, remembering which of five running agents is waiting on what. Taskling gathers every agent's questions and approval requests into one inbox.
- Removed the second subscription. Inference runs on plans developers already pay for: Codex via an existing ChatGPT plan, Grok via a Grok subscription, open-weight models via Arcee's inference service, or self-hosted endpoints. The app is free during beta.
- Shipped its own agent instead of driving yours. Unlike Conductor-style boards, Taskling has a built-in agent (Rust core) and assigns a model per agent or subagent: frontier model for the hard bug, cheap fast one for the theme switch.
- Launched on the last day of the year, into a quiet feed, and patched in public: v0.1.0 at 15:38 UTC, v0.1.1 at 17:14 UTC the same day.
- Left a crack in the story: the product page says deny rules are always enforced in Full auto mode, but a hands-on test found banned shell commands (creating a Git tag, reading a .env file) ran anyway in Approve all mode. The bundled guide discloses full shell access; the marketing line does not.

## What worked
- The X launch post logged about 73,900 views, roughly 46 times the account's baseline, per OffMedian's December 31 digest of viral X threads.
  Source: http://aifrontierpost.com/articles/arcee-taskling-parallel-coding-agents-beta-dec31/
- Subscription reuse is the adoption hook. "Bring the plan you already pay for" faces a much easier yes than another monthly bill, and it let a model lab sell a harness that also runs rivals' models.
- The attention framing travels. "Your agents are waiting on you" is a pain every multi-agent user recognizes in one sentence.

## Takeaways for LegCli
- Steal the bottleneck sentence. LegCli's equivalent: the constraint is no longer model quality, it is context continuity when a session dies. Say that before any feature list.
- Ride existing subscriptions in the pitch. LegCli already works across Claude Code, Codex, and others; "works with the agents you already pay for" should be above the fold, the way Taskling leads with it.
- A quiet-day launch can beat a crowded Tuesday. December 31 worked because the feed was empty and the product was downloadable that hour. LegCli's next release beat could target a holiday or weekend window deliberately.
- Never let the marketing line outrun the permission model. Taskling's first-day coverage is half about a deny rule that did not hold. For a tool that touches sessions and files, the safety claim is the product; verify it before the launch post, not after.
- Parallel agents move integration work to the end. Taskling's own demo needed a fifth agent pass to resolve merge conflicts. LegCli's handoff bundle is exactly the artifact that makes that endgame cheaper; position it there.
