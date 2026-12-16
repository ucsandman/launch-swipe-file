# Cline

## The launch
Cline is an open-source coding agent that started in July 2024 as Claude Dev, a VS Code extension Saoud Rizwan built for an Anthropic hackathon, and took the name Cline that October. It is Apache 2.0, free for individual developers, and model agnostic: bring your own API key, use a Claude or ChatGPT plan, run a local model, or pay Cline for inference. The launch that matters here is not one day. It is the compounding run from hackathon demo to the July 31, 2025 announcement of $32M in combined seed and Series A funding, then past five million installs, a CLI, JetBrains support, a desktop app, and cloud agents, all without ever charging for the agent itself.
Sources: https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust, https://www.thetoollib.com/reviews/cline/, https://cline.bot/blog/5m-installs-1m-open-source-grant-program

## What they did
- Gave the agent away and sold the model access around it. The extension, CLI, and desktop app cost nothing. Money comes from optional Cline credits, a $9.99 a month ClinePass for open-weight models, and custom priced Enterprise with SSO, central billing, and admin controls. The free thing is the distribution.
  Sources: https://better-design.com/blog/cline-ai, https://cline.bot/blog/clinepass-best-of-value-for-open-weight-models
- Made approval the default, not a setting buried in a menu. Every file edit and terminal command asks first, with auto-approve categories you raise one rung at a time and a YOLO mode for people who want none of it. Control is visible in the product, not promised in the marketing.
  Source: https://forgebench.blog/en/tools/cline-open-agent/
- Split thinking from doing. Plan mode can read and search but cannot modify files or run commands. Act mode carries the same conversation over and executes. You can even run a stronger model for Plan and a cheaper one for Act, which turns model choice into a per-phase decision.
  Source: https://orkio.si/blog/cline-guide
- Built checkpoints into a shadow Git repository. After every tool use, Cline snapshots the project files, including untracked ones, into a separate repo that never touches your own history. Restore can rewind files, the task conversation, or both. Undo is a first-class feature, not a git stash and a prayer.
  Sources: https://orkio.si/blog/cline-guide, https://forgebench.blog/en/tools/cline-open-agent/
- Went where developers already were. VS Code first, then its forks through Open VSX, JetBrains, a CLI 2.0 that brought the full agent to the terminal, a desktop app, and cloud agents in the browser that hand work back as a branch and pull request. No editor switch required at any step.
  Sources: https://cline.bot/blog/introducing-cline-cli-2-0, https://docs.cline.bot/usage/cloud-agents
- Turned a milestone into a grant program. At five million installs, Cline committed $1 million in credits to open-source projects, $1,000 to $10,000 at a time. The celebration was also a distribution channel pointed at exactly the people who build in public.
  Source: https://cline.bot/blog/5m-installs-1m-open-source-grant-program

## What worked
- Open source plus bring your own key removed both adoption fights at once. No seat fee to approve, no model lock-in to argue about, and the code is right there to inspect. GitHub Octoverse 2025 named Cline the fastest-growing AI open-source project by contributors, with 4,704% year-over-year contributor growth, and the repo sits around 72,000 stars.
  Sources: https://cline.bot/blog/cline-the-fastest-growing-ai-open-source-project-on-github-in-2025-thanks-to-you, https://better-design.com/blog/cline-ai
- The trust features became the pitch. Approvals, Plan and Act, and checkpoints are what reviewers lead with, and they are the reason an enterprise story works at all for a free extension. Samsung, SAP, and Salesforce are named as teams trusting it, and the $32M raise was framed entirely around enterprise trust.
  Sources: https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust, https://cline.bot/blog/cline-and-lg-cns-partner-to-develop-agentic-ai-solution-for-enterprise-development
- Installs kept compounding past the funding headline. Three point eight million installs at the Octoverse post, five million by the grant announcement, and Cline now claims over 11 million developers have installed the VS Code extension. Each surface added, CLI, JetBrains, desktop, cloud, fed the same count.
  Sources: https://cline.bot/blog/cline-the-fastest-growing-ai-open-source-project-on-github-in-2025-thanks-to-you, https://cline.bot/blog/5m-installs-1m-open-source-grant-program, https://www.getaight.ai/blog/what-is-cline/

## What did not work
- Free agent, unpredictable bill. The software costs nothing and the model can cost plenty. One cost breakdown put the same month of daily use anywhere from about $11 on a cheap open model to over $400 on a top Claude model. Bring your own key means bring your own cost management, and reviewers keep flagging loops and freezes that burn tokens while producing nothing.
  Sources: https://www.getaight.ai/blog/what-is-cline/, https://www.thetoollib.com/reviews/cline/
- Checkpoints solve undo inside one session and stop there. A checkpoint restores files and conversation within Cline. It does not carry decisions, dead ends, or reasoning to a different agent, a different harness, or a fresh session after a limit hits. The shadow repo holds what the files looked like, not why they look that way.
- The surface sprawl cuts both ways. Extension, JetBrains plugin, CLI, desktop beta, SDK, cloud agents, Kanban. Every surface is another place a session can start, stall, or hit a limit, and nothing in the model moves a task between them with its context intact.
  Source: https://better-design.com/blog/cline-ai
- Trust took a hit in February 2026 when a tampered CLI release sat live on npm for about eight hours. For a product whose whole pitch is approvals and visibility, a supply chain incident is the worst category of bad day, and reviewers still list it.
  Source: https://www.thetoollib.com/reviews/cline/

## Takeaways for LegCli
- Cline proves developers will adopt control features as the headline, not as fine print. Approvals and checkpoints are the marketing. LegCli should sell the handoff the same way: the record of decisions, dead ends, and next steps is the feature, named plainly, not buried under agent orchestration language.
- Steal the checkpoint framing and then go one step past it. Cline checkpoints rewind a session. LegCli carries a session forward to the next agent when the current one hits its limit. Same instinct, opposite direction: undo versus handoff. That contrast is a clean one-liner against every tool that only snapshots files.
- Bring your own model is now table stakes, so never argue about model pricing. Cline gives the harness away and meters inference. LegCli at $79 one-time does neither: no meter, no markup, no second subscription on top of the Claude or ChatGPT bill. Say that next to any free agent comparison, because free plus a $400 token month is not free.
- Plan and Act is a handoff hiding inside one product. The plan conversation carries into execution because Cline keeps it. The moment that same work moves to Claude Code, Codex, or a fresh Cline task, the carry-over ends. That seam is exactly where LegCli lives, and Cline users already understand why the seam matters because Plan to Act taught them.
- Every new surface Cline ships multiplies the problem LegCli solves. CLI, desktop, cloud, JetBrains: more places to start work, more sessions to lose. A handoff bundle in plain files in the repo works across all of them, including the ones that did not exist when the session started.
- The grant program is worth copying at indie scale. Cline turned an install milestone into $1 million of credits for open-source builders. LegCli cannot match the number, but a small number of free licenses for open-source maintainers who run multi-agent workflows buys the same kind of goodwill and public usage.
