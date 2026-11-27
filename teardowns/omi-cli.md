# Omi CLI

## The launch
On November 22, 2026, Omi CLI launched on Product Hunt and finished #8 Product of the Day with 97 upvotes and 17 comments. Omi CLI is a terminal coding agent that plans, edits, tests, and keeps working after you close the terminal. Version 0.5.0 shipped the same week with subagents that edit in parallel, each in its own git worktree, merged back three-way, plus built-in browser testing in headless Chrome. Pricing is a free plan with time limits, then Pro at $20 a month, Pro+ at $60, and Max at $200.
Source: https://openaimaster.ai/7-new-ai-tools-week-47-november-2026/

## What they did
- Led with the sentence that separates it from every other CLI agent: it "keeps going after you close the terminal." Persistence is the product, and the launch put it in the first line.
- Made the approval loop the demo. Every edit shows as a diff you approve: yes, no, or always. The agent runs tests and keeps fixing until they pass, so the launch story is a loop (plan, edit, test, fix) rather than a single generation.
- Turned model choice into a cost story. Omi auto-picks the model for each turn from 13 models (DeepSeek, Gemini, Gemma, gpt-oss, GLM among them), so everyday edits stay cheap and hard problems get a stronger model. You can also bring your own model, including running locally with Ollama.
- Shipped the undo button as a feature. The `/undo` command puts back every file the last task changed, even without git. That one command answers the fear every terminal agent creates.
- Gave the install in the review itself: `npm i -g @builditomi/cli`. One command, no signup wall in front of the first try.

## What worked
- 97 upvotes and 17 comments on Product Hunt on November 22, 2026, finishing #8 Product of the Day in a week crowded with agent infrastructure launches.
  Source: https://openaimaster.ai/7-new-ai-tools-week-47-november-2026/
- The week's round-ups singled it out as "the week's most practical developer tool," and the test loop, not the code generation, was named as the feature most likely to change a developer's day. The launch narrative (the loop) survived retelling intact.
  Source: https://openaimaster.ai/7-new-ai-tools-week-47-november-2026/
- The parallel-subagents-in-worktrees feature in v0.5.0 is the same mechanism bigger tools were shipping the same week (JetBrains Air, Caveman Code), so Omi rode a category wave instead of fighting it.

## What did not work
- The maker's benchmark is weak and the round-up said so: 10 out of 10 small tasks solved is the maker's own test on a small sample, judged by hidden tests the agent never saw. A launch that leans on a self-graded benchmark invites the caveat into every write-up.
  Source: https://openaimaster.ai/7-new-ai-tools-week-47-november-2026/
- #8 on a crowded Product Hunt day is respectable but not a breakout, and the round-up's own advice was "skip it if you already live inside Claude Code or Cursor." The launch never answered why a Claude Code user should add a second agent.

## Takeaways for LegCli
- Persistence is a headline, not a feature bullet. Omi won its launch week attention with "keeps working after you close the terminal." LegCli's version is "your session survives the agent hitting its limit." Say it first, in one line, before any feature list.
- The loop is the demo. Omi's story is plan, edit, test, fix, repeat. LegCli's story is the same shape: work, hit the limit, hand off, resume. Launch with a video of the loop completing, not a screenshot of the tool.
- An undo button is a trust feature. Omi's `/undo` answers the fear its own product creates. LegCli should name its equivalent in the launch: the handoff bundle is a file you can inspect, and the old session is never deleted by the handoff.
- Don't ship a self-graded benchmark. Omi's 10/10 claim became a caveat in every retelling. LegCli should launch with a real user story or a verifiable demo instead of a number it graded itself.
- Answer the "why add a second tool" question in the launch. Omi never did, and the round-up wrote its own answer. LegCli must say in one line why it belongs next to Claude Code instead of inside it.
