# Aider

## The launch
Aider is the original terminal coding agent. Paul Gauthier started it in April 2023, right after GPT-4 made LLM code patches plausible, and published it on GitHub on May 9, 2023, about two years before Claude Code. The pitch never changed: "AI pair programming in your terminal." It is Apache 2.0, free, bring your own API key, and works with almost any LLM including local models. There was no launch week and no funding announcement. The launch was a repo, a Hacker News thread, and then years of releases every one to three weeks through mid-2025.
Sources: https://github.com/Aider-AI/aider, https://aiwiki.ai/wiki/aider, https://shortlisted.tools/products/aider

## What they did
- Made git the whole interface. Every AI edit lands as its own commit with a generated message and an "(aider)" marker on the author or committer name. If a file has your uncommitted changes, Aider commits those first, separately, before the model touches anything. Undo is just git reset on Aider's own commit. No custom history system to learn, because the history system is the one you already have.
  Sources: https://zukko.pro/en/blog/aider-chto-eto, https://lossless-group.github.io/context-v-corpus/corpus/aider/
- Invented the repo map. Instead of dumping files into context, Aider builds a tree-sitter tagged, PageRank ranked map of the whole codebase, signatures and definitions rather than bodies, budgeted to about 1,000 tokens by default and biased toward files you mention in chat. The model knows what exists without paying to read all of it on every request.
  Sources: https://www.grafsoul.com/en/ai-tech/aider, https://wakii-site.vercel.app/blog/deep-dive-aider-ai-aider/
- Kept the session in a plain file. Memory across turns is `.aider.chat.history.md`, a markdown transcript appended on every message. Memory across sessions is git history itself. No database, no cloud account, nothing you cannot open in an editor or grep.
  Source: https://lossless-group.github.io/context-v-corpus/corpus/aider/
- Split the model roles. Architect mode, added in v0.58, lets one model propose the solution and a second, cheaper editor model turn it into file edits. Model choice became a per-phase decision years before the big harnesses made it a feature.
  Sources: https://aiwiki.ai/wiki/aider, https://www.reviewramble.com/github-repos/aider
- Published the benchmark instead of claiming the benchmark. The polyglot leaderboard runs 225 Exercism exercises across six languages and prints what each model cost per run next to how many it solved, from $1.30 on DeepSeek-V3.2-Exp to $29.08 on GPT-5 high reasoning in the November 2025 table. The README also carries a "Singularity" badge: the percentage of new code in the latest release that Aider wrote itself, 88% in one recent reading.
  Sources: https://shortlisted.tools/products/aider, https://www.reviewramble.com/github-repos/aider, https://wakii-site.vercel.app/blog/deep-dive-aider-ai-aider/

## What worked
- The narrow idea held up for years. The repo sits around 50,000 stars, with README badges claiming 6.8 million installs and roughly 15 billion tokens processed per week. For a solo project with no paid tier, no hosted plan, and no account to create, that is distribution most funded tools never reach.
  Sources: https://github.com/Aider-AI/aider, https://codetycoon.dev/blog/aider-review
- Its inventions became industry defaults. Repo maps, automatic commits with sensible messages, and model leaderboards all showed up here first and then everywhere. When Claude Code and its peers arrived, they validated the terminal form factor Aider had been shipping since 2023.
  Source: https://www.grafsoul.com/en/ai-tech/aider
- Free plus bring your own key removed both adoption fights. No seat fee to approve, no model lock-in, and the code is right there to inspect. The only bill is the model bill, and the leaderboard tells you roughly what that will be before you start.
  Sources: https://shortlisted.tools/products/aider, https://agentsai.fyi/agents/aider

## What did not work
- Git commits record what changed, not why. A commit message generated from chat history says what the edit was. It does not carry the decisions, the dead ends, the approaches already ruled out, or the next step. Start a fresh session, in Aider or anywhere else, and the new agent reads the diffs and re-derives the reasoning from scratch, including the parts that were already tried and failed.
- The chat history file is a transcript, not a handoff. `.aider.chat.history.md` preserves everything said, which is the opposite of what the next agent needs. Nobody loads a raw transcript into a fresh context window and gets a running start. The record exists and still does not transfer.
  Source: https://lossless-group.github.io/context-v-corpus/corpus/aider/
- It never adopted the newer harness layer. No tool-call loop, no MCP client, no subagents in the docs. Tool scoping means which files are added to the chat. As the category moved to MCP and skills, Aider stayed a pair programmer while users started expecting an agent.
  Sources: https://lossless-group.github.io/context-v-corpus/corpus/aider/, https://codetycoon.dev/blog/aider-review
- Maintenance slowed to a holding pattern. The last tagged GitHub release is v0.86.0 from August 2025, PyPI has 0.86.2 from February 2026, and the last commits on main landed in May 2026, mostly adding new model names. Reviewers now flag the slowdown first and the features second, and a community fork, cecli, has become the active branch of the family.
  Sources: https://codetycoon.dev/blog/aider-review, https://shortlisted.tools/products/aider, https://www.reviewramble.com/github-repos/aider

## Takeaways for LegCli
- Aider proved developers trust plain files in the repo as agent memory. A markdown transcript and git commits carried a tool to 50,000 stars with no cloud anything. LegCli's handoff bundle in plain files is the same bet. Say so plainly: no account, no sync service, the record lives where the code lives.
- The gap Aider left is exactly the product. Commits hold what changed. Transcripts hold everything said. Neither holds decisions made, hypotheses ruled out, and ranked next steps in a form a fresh agent can load. That middle layer is the handoff, and Aider users have been missing it since 2023 without a name for it.
- Steal the repo map lesson for bundle design. Aider won by budgeting context: about 1,000 tokens of ranked signatures beat a whole codebase dump. A handoff bundle should be ranked and budgeted the same way, most load-bearing facts first, because the next agent pays for every token it reads.
- Steal the leaderboard move at indie scale. Aider published cost per benchmark run per model and let the numbers sell the tool. LegCli can publish the equivalent receipt: tokens and minutes saved resuming from a bundle versus re-explaining from a transcript, measured on real sessions, updated as models change.
- The Singularity badge is worth copying in spirit. One honest, checkable number on the README that updates itself beats a paragraph of claims. For LegCli that could be handoffs completed across different agents, or sessions resumed after a limit hit.
- A stalled tool is a migration moment. Aider users facing a quiet repo and a fork are already deciding where their workflow goes next. Every tool that slows down, pivots, or shuts down strands its users' session context. A handoff format that works across Claude Code, Codex, and whatever comes next is insurance against exactly that, and $79 one-time with no meter reads well next to free software whose real cost is starting over.
