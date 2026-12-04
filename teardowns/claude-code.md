# Claude Code

## The launch
Claude Code is Anthropic's agentic coding tool: a terminal-native agent that reads a codebase, edits files, runs commands and tests, and iterates until a task is done. It began in September 2024 as a side project by Anthropic engineer Boris Cherny, launched as a limited research preview on February 24, 2025 alongside Claude 3.7 Sonnet, and reached general availability on May 22, 2025 at Code with Claude, Anthropic's first developer conference, alongside Claude Opus 4 and Claude Sonnet 4. The launch that matters most for LegCli is not the GA but the September 29, 2025 2.0 release, which shipped a native VS Code extension in beta, a refreshed terminal interface, and a checkpoint system that saves code state before each change. The product's core promise is long autonomous runs; its core constraint, the one every user feels, is the finite context window.
Sources: https://www.taskade.com/blog/claude-code-history, https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously

## What they did
- Launched quietly, then let the product do the talking. The February 2025 research preview shipped with almost no marketing: a blog post and a waitlist-free rollout to Pro subscribers. Developers discovered it by using it, and the word of mouth came from real work, not a launch campaign.
- Made general availability a conference moment. GA arrived at Anthropic's first dev conference, Code with Claude, bundled with the Claude 4 model family. The model step-change gave the press a reason to cover the tool, and the tool gave developers a reason to try the models.
- Shipped session persistence as infrastructure, not a feature. Every conversation is saved locally as plaintext JSONL under `~/.claude/projects/`, which makes `--continue`, `--resume`, `/branch`, `/rewind`, and `/compact` possible without any server. The persistence is invisible until you need it, then it is the whole product.
- Named the context problem in the product itself. `/context` shows what is using space, `/compact` compresses history with a focus prompt, and auto-compaction kicks in near the limit. Anthropic put the limit in the UI instead of hiding it, so managing context became a skill users learn rather than a failure they hit.
- Turned 2.0 into a delegation story. The September 2025 release was framed as "enabling Claude Code to work more autonomously": checkpoints so you can rewind a bad turn, a VS Code extension so the work is visible, Sonnet 4.5 as the new default. The headline was trust, not capability.
- Bundled the tool into the subscription instead of pricing it separately. Claude Code ships inside Pro and Max plans, so adoption never faced a purchase decision. Usage is metered by plan limits, and `/usage` shows where you stand.

## What worked
- Claude Code passed $500 million in annualized revenue in October 2025, about five months after GA, and crossed $1 billion in December 2025, roughly six months after GA.
  Source: https://www.stateofclaude.com/whats-new/topics/revenue-and-funding
- By February 2026 the run rate was over $2.5 billion, more than doubling since the start of 2026, with weekly active users doubling since January 1, 2026, and enterprise users supplying more than half of revenue.
  Source: https://aeovision.ai/articles/claude-code-geo-statistics-2026/
- Anthropic captured about 54% of enterprise coding LLM spend, up from 42% six months earlier, a lead driven largely by Claude Code.
  Source: https://aeovision.ai/articles/claude-code-geo-statistics-2026/
- More than 300,000 business customers by October 2025, with usage growing 10x in three months.
  Source: https://www.stateofclaude.com/whats-new/topics/revenue-and-funding
- The session model became the category default. `--resume`, `/compact`, and `/rewind` are now the vocabulary every competing coding agent copies, and the JSONL-on-disk design made the whole session inspectable, which built trust with developers who distrust black boxes.
  Source: https://code.claude.com/docs/en/how-claude-code-works?ref=cms.llms.blog

## What did not work
- Compaction is lossy, and the loss is quiet. Auto-compaction summarizes the conversation, and the summary keeps requests and key code, but a detailed rule typed in the second message may not survive it. The product warns you with `/context`, but it cannot tell you what was forgotten.
  Source: https://www.syncdev.com/blogs/claude-code-long-sessions-context-memory, https://www.flowmedia.be/insights/courses/claude/04-context-management
- Sessions are local and machine-bound. The JSONL files live under `~/.claude/projects/` on one machine, tied to one working directory. There is no supported way to move a live session to another machine, another agent, or a teammate. The handoff story stops at the edge of the laptop.
  Source: https://code.claude.com/docs/en/how-claude-code-works?ref=cms.llms.blog
- Checkpoints do not cover everything. `/rewind` restores Claude's file edits, not files created or changed by bash commands, background subagents, or symlinked paths. Teams that trusted checkpoints as a safety net found the gaps the hard way.
  Source: https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously
- Usage limits hit the heaviest users first. Plan limits are the real ceiling for power users, and the limit arrives as a rate limit, not a product decision. The loudest complaints about Claude Code are not about quality, they are about being cut off mid-task.
  Source: https://www.stateofclaude.com/whats-new/topics/revenue-and-funding
- The launch had no try-before-you-install path. You cannot see the value of an agentic terminal tool without running it in your own repo, so the preview relied entirely on developers already paying for Pro. The product earned its growth from its installed base, not from a demo.

## Takeaways for LegCli
- Claude Code is the market LegCli sells into. It made context limits a problem every developer now recognizes, and its own answer (compaction) is lossy by design. LegCli's pitch writes itself: when Claude Code's session hits the wall, the handoff bundle carries the decisions, the constraints, and the state somewhere compaction cannot lose them.
- Steal the invisible-infrastructure move. Claude Code's JSONL sessions work because they are files on disk, inspectable and portable by accident. LegCli should make that portability deliberate: a bundle you can read, diff, and hand to any agent, not a black-box export.
- Name the gap Claude Code leaves open, in one sentence. Its sessions are bound to one machine and one directory. LegCli's wedge is cross-machine, cross-agent handoff. Say it that plainly on the landing page.
- Copy the `/context` honesty. Anthropic shows the limit instead of hiding it, and users trust the tool more for it. LegCli should show what a bundle preserves and what it drops, up front, in the bundle itself.
- Ship a sample bundle anyone can inspect. Claude Code has no demo path, and that is its one real launch weakness. A public sample handoff bundle, viewable in the browser with zero install, would let LegCli demo the core idea the way Claude Code never could.
- Lead with a real number when you have one. Claude Code led every announcement with revenue and usage figures. LegCli should start counting handoffs completed and sessions resumed now, so the launch has its own proof number instead of adjectives.
