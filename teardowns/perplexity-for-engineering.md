# Perplexity for Engineering

## The launch
Perplexity launched Perplexity for Engineering on December 17, 2026, announced on X and live the same day in its Mac app and a CLI for macOS and Linux, for Pro, Max, and self-serve Enterprise subscribers. The pitch in one line: Perplexity is now a coding agent across local dev environments, remote machines, and the cloud, orchestrating frontier models and persistent Teammates from a single workspace.
Sources: https://siliconangle.com/2026/12/17/perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor/, https://dealroom.co/news/183106-perplexity-ships-coding-agent-that-switches-models-mid-task/

## What they did
- Made the harness the product and the model a replaceable part. Every task runs on one shared harness, Code Mode, which keeps the conversation, codebase knowledge, and product decisions independent of the model, so developers can switch frontier models mid-task or pair one model to write and another to review.
  Sources: https://dealroom.co/news/183106-perplexity-ships-coding-agent-that-switches-models-mid-task/, https://dev.to/argumentmoney8117/perplexity-for-engineering-makes-the-harness-the-product-the-model-becomes-a-replaceable-part-3dp9
- Sold placement, not just intelligence. Connected Devices links a laptop, workstation, and remote Linux or GPU servers to the app and CLI, imports existing SSH configs, and can import skills, MCPs, and sessions from Claude Code, Codex, and Cursor. Migration friction was treated as a launch feature.
  Source: https://dealroom.co/news/183106-perplexity-ships-coding-agent-that-switches-models-mid-task/
- Put persistence in the headline. Teammates are persistent agents with standing assignments that keep working after the laptop closes and report progress, with consequential actions held for approval. Long-running work was framed as a teammate, not a background job.
  Sources: https://siliconangle.com/2026/12/17/perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor/, https://www.siliconreport.com/perplexity-launches-coding-agent-spanning-local-remote-and-cloud
- Waited for internal adoption, then used it as proof. CEO Aravind Srinivas said on X that the launch was held until Perplexity engineers adopted the tool organically, and that 80% of the company's pull requests were being created with it by the first week of December.
  Source: https://siliconangle.com/2026/12/17/perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor/
- Shipped a benchmark claim with the announcement. Perplexity said its CLI ranked first on the Artificial Analysis Coding Agent Index v2.1 at 60.2, using Gemini 4 Carbon to write code and Claude Opus 5.5 to review. That is a company-published claim, and coverage flagged it as provisional until independently listed.
  Sources: https://dealroom.co/news/183106-perplexity-ships-coding-agent-that-switches-models-mid-task/, https://etn.media/articles/2026-12-18-perplexitys-coding-agent-bets-on-orchestration-what-leaders-should-believe

## What worked
- The one-sentence repositioning did the spreading. Search company becomes coding agent is a category jump editors can headline without explanation, and the launch drew same-day coverage framing it against Claude Code, Cursor, and Codex.
  Source: https://siliconangle.com/2026/12/17/perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor/
- Model switching mid-task named a pain every multi-model user already feels: context trapped inside one model session. Code Mode keeping decisions in the harness is the detail coverage repeated.
  Source: https://aifrontierpost.com/articles/perplexity-for-engineering-coding-agent-top-coding-index-dec17/
- The internal adoption number, 80% of pull requests, is stronger launch proof than a benchmark. It says the builders trust it with their own shipping, in a number anyone can repeat.
  Source: https://siliconangle.com/2026/12/17/perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor/
- Limits were visible at launch: Mac app and macOS or Linux CLI only, with Windows and browser versions promised soon, and the agent itself runs in Perplexity's cloud while shell and file tools run on a chosen machine. Persistence here means persistence inside Perplexity's workspace.
  Sources: https://siliconangle.com/2026/12/17/perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor/, https://news.sulat.com/2026/12/18/perplexity-for-engineering/

## Takeaways for LegCli
- Perplexity validates the core LegCli claim from the other direction: context should live outside any one model. Their answer is a proprietary harness in their cloud. LegCli's answer is a handoff bundle in plain files in your repo. Say that contrast plainly: their context survives a model switch inside Perplexity, yours survives leaving the tool entirely.
- Steal the import move. Perplexity imports sessions, skills, and MCPs from Claude Code, Codex, and Cursor because migration is the real competitor. LegCli onboarding should start from the session you already have in another agent, not from a blank setup.
- Copy the internal proof format, at indie scale. One honest number about real use, such as sessions handed off or limits survived, beats a benchmark chart. Publish the number with the launch post, not in a later recap.
- Name the seam they leave open. Teammates keep working after the laptop closes, but the task state lives in their cloud and on their plans. A $79 one-time tool with no subscription and no cloud account is a different promise, and the launch copy should put those two facts side by side.
