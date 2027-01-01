# Chord

## The launch
Chord launched via Show HN on December 28, 2026 as a multiplayer desktop workspace for coding agents: the team co-edits a live plan.md with visible cursors, each agent then works in its own Git worktree lane on its own branch, and diffs and pull requests are reviewed beside the plan. It supports 25 coding agents (six as native chat including Claude Code and Codex, the rest in a built-in terminal), runs on macOS, Windows, and Linux, and is free for up to five seats.
Sources: https://vertical-news.pdszxh.workers.dev/article/chord-multiplayer-coding-agents-dec-2026, https://www.iholyshit.com/en/chord-multiplayer-ade-25-agents-free5-20261228

## What they did
- Built the full loop before launching: plan co-editing with version history, lane isolation, fork a reply into a new worktree, rewind conversation and files to an earlier message, import existing Claude Code and Codex sessions, one MCP server written into every agent's config, Linear/Jira/GitHub issue linking, role-based invite links that expire in seven days.
- Priced for team trial: free up to five seats with no card, every feature on every plan, model usage billed by providers directly.
- Kept the local-first story: repositories, worktrees, session history, and credentials stay on your machine; work items, documents, and shared diffs sync.
- Launched under a category-acronym title, "Multiplayer ADE for Teams Alignment," and pointed HN at a landing page whose scroll behavior drew an immediate complaint.

## What worked
- Almost nothing, on the day. The Show HN post scored 9 points with two comments, one of them a straight complaint that the landing page scrolling is so distracting the product cannot be taken seriously.
  Source: https://www.iholyshit.com/en/chord-multiplayer-ade-25-agents-free5-20261228
- Secondary coverage still picked it up: multiple AI news digests relayed the launch within 48 hours, because the feature set is genuinely differentiated. The product was legible to summarizers even when HN shrugged.
- The free-five-seats tier and provider-billed usage remove the two standard objections before they are raised.

## Takeaways for LegCli
- This is the cautionary teardown: a complete product, a real wedge (plan plus lanes plus review), and 9 HN points. The failure was packaging, not engineering. "ADE" is a category nobody searches for; the title never said the pain.
- Title the launch after the moment of pain, not the category. Chord's own best sentence was buried: teams aligning plans in a group chat while agents overwrite each other. LegCli's title should name the limit-hit moment the same way.
- The landing page is part of the launch artifact. One scroll complaint in a two-comment thread became the story. Test the page like a release, on the machine and browser HN will use.
- Digest coverage is a second channel that does not need HN to work. Chord got relayed because its launch page stated concrete numbers (25 agents, five free seats) that summarizers could lift. Give every launch page liftable numbers.
- Importing existing sessions is table stakes in this category now. Chord imports Claude Code and Codex sessions on day one; LegCli should say the same, loudly, wherever it launches.
