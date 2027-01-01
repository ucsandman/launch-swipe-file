# Gemini CLI

## The launch
Google introduced Gemini CLI on June 25, 2025 as a free, open-source AI agent for the terminal, Apache 2.0, with Gemini 2.5 Pro behind it. The offer was the headline: sign in with a personal Google account and get 60 model requests per minute and 1,000 model requests per day at no charge, with a context window of up to 1 million tokens. It was integrated with Gemini Code Assist so the same account covered VS Code and the terminal.
Sources: https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-cli-open-source-ai-agent/, https://www.itechguides.com/google-unveils-gemini-cli-a-free-open-source-ai-coding-agent-what-happened-after-the-2025-launch/

The second launch undid the first. On May 19, 2026 Google announced Antigravity CLI as the unified terminal experience, and on June 18, 2026 Gemini CLI stopped serving requests for free users and for Google AI Pro and Ultra subscribers. Enterprise Code Assist Standard and Enterprise access continued, and the repo stayed Apache 2.0. For an individual developer, the tool they had built a year of habits and session history in stopped answering in under a month from announcement to cutoff.
Sources: https://github.com/google-gemini/gemini-cli/discussions/27274, https://pandromeda.com/software/antigravity-cli-vs-gemini-cli-what-changed-and-how-to-migrate

## What they did
- Led with a number nobody could match. 1,000 free requests a day was not a trial, it was enough for real daily work, and Google said so plainly: the industry's largest usage allowance. Every comparison table since has had to print that row.
  Source: https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-cli-open-source-ai-agent/
- Open-sourced the client, kept the model. Apache 2.0 meant developers could inspect the agent loop, the tools, and the security surface. It did not mean the hosted Gemini access behind it was guaranteed, a distinction that only became visible a year later.
  Sources: https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-cli-open-source-ai-agent/, https://www.itechguides.com/google-releases-gemini-cli-free-and-open-source-ai-agent-for-developers-what-changed/
- Built memory as plain Markdown. `GEMINI.md` files load at global, workspace, and just-in-time tiers and are sent with every prompt. `/memory show` prints exactly what the model gets. Instructions live in a file the user can read, edit, and commit.
  Sources: https://agexs.dev/docs/guides/gemini-cli-memory, https://www.cobrain.space/blog/gemini-cli-memory
- Saved every session automatically, per project, under `~/.gemini/tmp/<project_hash>/chats/`, with `/resume` and `gemini --resume` to reopen one, named save points via `/chat save`, and file checkpointing into a shadow git repo for `/restore`. Resume inside Gemini CLI is genuinely good.
  Sources: https://shuriken.sh/guides/gemini-cli-resume-session, https://agexs.dev/docs/guides/gemini-cli-memory
- Shipped weekly and in public. Stable, preview, and nightly channels, MCP support, extensions, and a GitHub Actions integration in beta by August 2025 kept the repo looking alive between launch beats.
  Sources: https://www.aifoss.dev/blog/gemini-cli-foss-review-2026/, https://www.itechguides.com/google-releases-gemini-cli-free-and-open-source-ai-agent-for-developers-what-changed/

## What worked
- The free tier bought distribution fast. The repo reached roughly 50,000 GitHub stars within about a week and passed 100,000 by May 2026, with later counts around 107,000 to 110,000 in late 2026. Free plus a frontier model plus a 1M token window is a hard combination to ignore.
  Sources: https://aiwiki.ai/wiki/gemini_cli, https://fastero.com/blog/gemini-cli, https://grasppy.com/radar/repo/google-gemini/gemini-cli/
- `GEMINI.md` taught a generation of users that agent context belongs in a checked-in file. The configurable context filename even lets a team point Gemini CLI at the same rules file other agents read, instead of maintaining a copy per harness.
  Source: https://dev.to/jeff_feldman_7ab3898/12-gemini-cli-tricks-i-wish-i-knew-before-my-first-long-session-2026-mac-4h0o
- Automatic session saving removed the "did I save that chat" failure mode. Every conversation is recorded as it goes, searchable in the resume browser, with 30-day default retention.
  Sources: https://shuriken.sh/guides/gemini-cli-resume-session, https://www.cobrain.space/blog/gemini-cli-memory

## What did not work
- The session record never leaves the harness. Sessions are JSONL files in Gemini CLI's own per-project folders. `/resume share` exports a transcript. Neither is working context another agent can load: decisions, ruled-out approaches, and where the work stopped still have to be re-explained by hand in Claude Code, Codex, or Antigravity CLI.
  Sources: https://shuriken.sh/guides/gemini-cli-resume-session, https://agexs.dev/docs/guides/gemini-cli-memory
- The migration proved the point at platform scale. Google's own transition kept Agent Skills, Hooks, Subagents, and Extensions, and shipped a migration guide for config, skills, and MCP servers. Session history and in-flight work were not on that list. The config moved. The work did not.
  Sources: https://github.com/google-gemini/gemini-cli/discussions/27274, https://pandromeda.com/software/antigravity-cli-vs-gemini-cli-what-changed-and-how-to-migrate
- Free was a launch tactic, not a commitment. The same allowance that won the launch was withdrawn for individuals 12 months later, and the quota pages kept describing the old free tier after the cutoff, which is its own trust cost.
  Sources: https://fastero.com/blog/gemini-cli, https://www.software-lifecycle.com/software/gemini-cli
- Checkpointing is off by default. The file-level undo that protects a long session has to be turned on in settings before you need it, so the users most likely to need `/restore` are the ones who never enabled it.
  Source: https://agexs.dev/docs/guides/gemini-cli-memory

## Takeaways for LegCli
- Gemini CLI is the cleanest proof that harnesses get replaced under their users. A tool can win 100,000 stars, become a daily driver, and stop serving individuals inside a year. The pitch writes itself: your harness will change, your work should not have to start over. That is a stronger claim than any context-limit story, because Google just demonstrated it.
- Steal the `GEMINI.md` lesson, then go one layer deeper. Plain Markdown context won because users could read and commit it. A handoff bundle should meet the same bar: decisions, dead ends, and ranked next steps in plain files any agent can load, not a transcript export only the originating harness understands.
- Name the migration gap directly. Every harness migration guide moves config, skills, and MCP servers. None moves the session. LegCli can own that sentence: config migrates, work does not, unless you bundle it.
- The $79 one-time price is the opposite of the Gemini CLI arc. Free tier withdrawn, tiers reshuffled, successor tool announced: that is what rented access looks like. Pay once, keep your place regardless of which harness is serving requests this quarter, and the 30-day guarantee covers the bet. Say it against this example, not in the abstract.
- Compatibility target, in order: a LegCli bundle should load cleanly into Antigravity CLI first, since that is where displaced Gemini CLI users landed, and read `GEMINI.md` style context files so existing project rules carry over without a rewrite.
