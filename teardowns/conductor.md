# Conductor

## The launch
Conductor is a Mac app for running coding agents in parallel. It does not ship its own agent or model. It runs Claude Code, Codex, Cursor Agent, and OpenCode inside separate workspaces, each with its own Git worktree, branch, chat, terminal, and diff view. Melty Labs, the YC Summer 2024 team behind the Melty editor, first shipped Conductor in July 2025. The launch that matters for LegCli is the second one: on November 4, 2026 the team announced it was joining Meta, briefly planned to shut down Conductor Cloud, then reversed that plan on November 13, 2026 and kept shipping. The site now lists the product as Conductor from Meta. A tool built to coordinate other people's agents got acquired by one of the companies that makes the agents, and its users got nine days of shutdown whiplash in between.
Sources: https://innfactory.ai/en/ai-harness/conductor/, https://continuumcode.ai/guides/what-is-conductor/, https://digicrusader.com/product/melty-ai/

## What they did
- Sold the board, not the brain. Conductor supplies no model and resells no inference. Every workspace runs a first-party harness, Claude Code, Codex, Cursor, or OpenCode, on a subscription or API key the user already holds. The pitch is pure orchestration: many agents at once, none of them colliding.
  Source: https://continuumcode.ai/guides/what-is-conductor/
- Made the worktree the unit of work. Each task gets its own Git worktree and branch, with chat, files, terminal, checks, diff review, and pull request scoped to that one branch. Isolation is the feature. Review and merge is the loop.
  Source: https://recatools.com/ai-directory/conductor-build/
- Kept the local app free and charged for the cloud. The Mac app is free with your own agent subscriptions. Paid Pro, Teams, and Enterprise plans added Conductor Cloud, remote sandboxes so agents keep working after the laptop closes, plus multiplayer and an API. Prices stopped being published after the Meta move.
  Source: https://continuumcode.ai/guides/what-is-conductor/
- Shipped past the desktop. An iOS app arrived in September 2026, Conductor Cloud launched July 30, 2026, and releases continued through December 2026, including Antigravity support in version 0.103.0 on December 3, 2026. Since version 0.95.0 on November 16, 2026, agents in local workspaces can create workspaces themselves, start other agents, and follow up on replies.
  Sources: https://www.everydev.ai/tools/conductor, https://innfactory.ai/en/ai-harness/conductor/
- Pivoted in public. Melty was an open-source, VS Code based AI editor. The team killed that direction, redirected melty.sh to conductor.build, and Y Combinator now lists the company as Conductor with Melty under previous launches. The editor is dormant. The control room replaced it.
  Source: https://digicrusader.com/product/melty-ai/

## What worked
- The category framing landed. Reviewers describe Conductor the same way without prompting: a board instead of a pile of terminal tabs, a control room for coding agents, the workspace layer above the agents. When every writeup repeats your one sentence back, the sentence works.
  Sources: https://continuumcode.ai/guides/what-is-conductor/, https://innfactory.ai/en/ai-harness/conductor/
- Bring your own subscription removed the pricing fight. Because Conductor bills no model usage, trying it costs nothing on top of a Claude or ChatGPT plan the developer already pays for. Adoption friction is a download, not a procurement decision.
  Source: https://continuumcode.ai/guides/what-is-conductor/
- The Meta acquisition validated the layer. A team that shipped in July 2025 was acquired by November 2026, roughly sixteen months later. Whatever the terms, the orchestration layer above the harnesses was worth buying rather than rebuilding.
  Source: https://recatools.com/ai-directory/conductor-build/
- Shipping cadence survived the acquisition. The changelog shows several releases per week through November and into December 2026, including new harness support after the deal. The reversal of the shutdown plan was backed by actual releases, not just a statement.
  Source: https://innfactory.ai/en/ai-harness/conductor/

## What did not work
- The shutdown announcement burned trust it then had to buy back. On November 4, 2026 the plan was Conductor Cloud read-only, then shut down November 20, with the local app winding down in early 2027. On November 13 that was struck out. Reviewers now tell users to keep work in Git and avoid building critical processes around Conductor until the roadmap settles. Nine days of whiplash did lasting positioning damage.
  Sources: https://digicrusader.com/product/melty-ai/, https://recatools.com/ai-directory/conductor-build/
- Pricing went dark. Until early November 2026 the page listed Free, Pro at $50 a month, and Teams at $60 per user a month. After the Meta move the pricing page was withdrawn. A paid plan with no published price reads as a product being absorbed, whatever the team says.
  Source: https://recatools.com/ai-directory/conductor-build/
- macOS only, still. Windows and Linux are a waitlist, there is an iPhone app but no Android app, and local workspaces run agents directly on the system without sandboxing. The developers most likely to run fleets of agents on Windows or Linux boxes are locked out of the flagship orchestration tool.
  Source: https://continuumcode.ai/guides/what-is-conductor/
- Parallel workspaces multiply the context problem instead of solving it. Conductor isolates each agent in its own worktree, but nothing in the model carries decisions between workspaces or between harnesses. Start a task in Claude Code, hit the limit, and the workspace holds a branch and a diff, not the reasoning that produced them. Orchestration without handoff is just more sessions to lose track of.

## Takeaways for LegCli
- Conductor proves the layer above the harnesses is a real market, and LegCli lives in the same layer. Conductor coordinates agents while they run. LegCli carries a session across the moment one agent stops and another starts. Same floor of the stack, adjacent job, no direct collision. Say that plainly: Conductor runs them in parallel, LegCli keeps your place when one hits the limit.
- Steal the bring your own subscription framing. Conductor never resells inference, so it never argues about model pricing. LegCli at $79 one-time is the same move: no meter, no markup on tokens, no second subscription stacked on the Claude or ChatGPT bill. One number, paid once.
- The worktree is the shared primitive. Conductor made the Git worktree the unit of agent work, and LegCli's guarded Land flow for agent worktrees speaks the same language. Landing copy that names worktrees, branches, and diffs will read as native to Conductor users, because it is their daily vocabulary.
- Windows is the open flank. Conductor is Mac only with a waitlist for everyone else. A cross-platform handoff tool that works where the orchestration tools do not has a segment the category leader cannot serve. Name the platform gap directly instead of competing on the Mac desktop.
- Acquisition whiplash is a sales argument for local, owned state. Conductor users spent nine days not knowing if their workspace layer would exist in 2027. A handoff bundle that lives in the repo, in plain files the user owns, cannot be shut down by an acquirer. That is a durability claim no venture backed orchestration app can match.
- Watch the agent spawning agents feature. Since November 16, 2026 Conductor agents can create workspaces and start other agents. Every agent spawned that way is a session that will hit a limit, need a handoff, or need its decisions carried somewhere. Multi-agent spawning multiplies exactly the problem LegCli solves.
