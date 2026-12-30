# Goose

## The launch
Goose started as "codename goose," an open-source AI agent Block introduced on January 28, 2025. The pitch was not another editor or autocomplete. It was a local agent you could point at real work: navigate a codebase, debug production, write docs, run commands, edit files, and connect to other systems through MCP extensions. It shipped as a desktop app and a CLI, Apache 2.0, bring your own model provider, no Block account required to run it.
Sources: https://venturebeat.com/programming-development/jack-dorsey-is-back-with-goose-a-new-ultra-simple-open-source-ai-agent-building-platform-from-his-startup-block, https://www.gadgets360.com/ai/news/jack-dorsey-block-codename-goose-ai-agent-open-source-automate-coding-tasks-7587430, https://en.wikipedia.org/wiki/Goose_(AI_agent)

The second launch mattered more than the first. On December 9, 2025, the Linux Foundation announced the Agentic AI Foundation (AAIF) with three founding projects: Anthropic contributed MCP, OpenAI contributed AGENTS.md, and Block contributed goose. Two of the three are formats and protocols. Goose is the one you can install. The repo and governance later moved from Block to the AAIF, landing at `aaif-goose/goose` in April 2026.
Sources: https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents, https://dev.to/kaitoii11/getting-to-know-goose-the-open-source-ai-agent-behind-the-agentic-ai-foundation-ho3, https://en.wikipedia.org/wiki/Goose_(AI_agent)

## What they did
- Sold neutrality, not a model. Goose works with more than 15 providers, from Anthropic, OpenAI, and Google to Ollama, OpenRouter, Azure, and Bedrock, plus any OpenAI-compatible endpoint. When a better model ships, goose gets better without Block shipping anything. The harness is the product, the model is a config line.
  Source: https://aitamer.news/posts/tools-review-goose/
- Made every capability an MCP extension, including its own shell and file tools. There is no privileged built-in tool layer to learn separately. If you can run an MCP server, you can extend goose, and you can add an extension mid-session instead of declaring your whole toolset up front.
  Sources: https://aitamer.news/posts/tools-review-goose/, https://platform.test.zdnet.com/article/blocks-new-open-source-ai-agent-goose-lets-you-change-direction-mid-air/
- Packaged repeatable work as recipes. A recipe is a YAML or JSON file with instructions, a prompt, typed parameters, the extensions it needs, which tools it may use, the provider and model, and retry rules. Recipes can be validated offline, shared, scheduled on a cron, and run headless. That is the unit of reuse: not a chat transcript, a checked-in file.
  Sources: https://aitamer.news/posts/tools-review-goose/, https://aifrontierpost.com/articles/goose-open-source-agent-cli-recipes-mcp-tutorial/
- Treated sessions as resumable local state. You can name a session, resume it, fork it, list sessions, and export one to markdown. Underneath, sessions live in a local SQLite database under the goose data directory, and recent model requests are kept as JSONL logs.
  Sources: https://azizsaif.com/ai-tools/goose/, https://aitamer.news/posts/tools-review-goose/
- Gave the project away at the right moment. Contributing goose to the AAIF next to MCP and AGENTS.md turned a corporate open-source release into shared infrastructure. Block got credit for building it and stopped carrying the "why would I bet on Block's agent" objection.
  Sources: https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents, https://cloudparts.dev/foundations/agentic-ai-foundation/

## What worked
- The foundation move compounded. The AAIF went from 49 founding member organizations to 310 in its first year, and from 3 projects to 10, with goose still named as one of the tools developers use to build and run agents. Goose rides that distribution every time the foundation announces anything.
  Source: https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents
- Adoption kept climbing without a paid tier. The repo stood at about 57,900 GitHub stars on December 19, 2026, gaining 315 stars in the week from December 12 to 19, with v1.64.0 shipping December 17. Free plus bring your own key means the only bill is the model bill.
  Source: https://aifrontierpost.com/articles/goose-open-source-agent-cli-recipes-mcp-tutorial/
- Recipes answered the "what do I do with it on day two" question. A session is a one-off. A recipe is a workflow a teammate can run, a cron can trigger, and CI can execute. Most agent launches demo a task. Goose shipped a format for repeating the task.
  Sources: https://aitamer.news/posts/tools-review-goose/, https://ai-solutions.wiki/tools/goose/

## What did not work
- Session state is portable inside goose and nowhere else. Sessions sit in goose's own SQLite database. Export gives you a markdown transcript. Resume and fork work if the next agent is also goose. Start the same job in Claude Code, Codex, or anything else and the record does not transfer as working context: decisions, dead ends, and next steps have to be re-derived or re-explained by hand.
  Sources: https://aitamer.news/posts/tools-review-goose/, https://azizsaif.com/ai-tools/goose/
- Recipes capture the task before it runs, not what was learned while running it. A recipe says what to do, with which tools and which model. It does not record which approach failed at 2 a.m., which hypothesis got ruled out, or where the work actually stopped. The reusable artifact and the session record are two different files, and goose only standardizes the first one.
  Source: https://aitamer.news/posts/tools-review-goose/
- General-purpose cuts both ways. Goose is deliberately not just a coding agent, which widens the audience and blurs the pitch. Coding-specific rivals can say exactly who they are for. Goose has to explain itself every time, and its default fully autonomous permission mode puts the safety lines on the user to draw.
  Sources: https://aifrontierpost.com/articles/goose-open-source-agent-cli-recipes-mcp-tutorial/, https://aitamer.news/posts/tools-review-goose/

## Takeaways for LegCli
- The AAIF founding trio names the missing fourth piece. MCP standardizes how agents reach tools. AGENTS.md standardizes how a repo instructs an agent. Goose is a reference agent. None of the three standardizes how work moves from one agent session to the next. That gap is LegCli's whole pitch, and it can be stated in one sentence next to names every agent developer already knows.
- Steal the recipe lesson for bundle design. Goose won reuse by making the artifact a plain, validatable file with typed fields, not a transcript dump. A handoff bundle should read the same way: decisions, ruled-out approaches, and ranked next steps in a structure a fresh agent can load and a human can skim, checked before it is handed over.
- Neutrality is the selling point, so say it the way goose does. Goose never asks you to marry a model. LegCli should never ask you to marry a harness. The line writes itself: start in Claude Code, hit the limit, finish in Codex or goose, keep your place. Provider-neutral is a feature goose users already paid attention to, and $79 one-time with no meter fits the bring-your-own-key crowd.
- A SQLite session store is the foil. Every harness keeps its own session database, transcript format, and resume command, and every one of them strands the work inside that harness. LegCli's bundle in plain files, readable by any agent, is the opposite bet. Name the contrast directly instead of describing features in the abstract.
- Watch the foundation, do not chase it. If the AAIF ever standardizes session handoff, the format will matter more than any single tool. Until then, the practical move is compatibility: make sure a LegCli bundle loads cleanly into goose sessions and recipes, so goose's distribution becomes LegCli's on-ramp instead of its competition.
