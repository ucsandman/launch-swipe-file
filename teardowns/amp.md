# Amp (Sourcegraph)

## The launch
Amp is Sourcegraph's autonomous coding agent, built to run in the terminal and inside editors, taking a plain-language task and carrying it through multi-file edits, shell commands, and tests on its own. It entered research preview in May 2025 as the successor to Cody, Sourcegraph's earlier assistant, and the waitlist was lifted on May 15, 2025. Cody Free and Pro were discontinued in July 2025 and their users were pointed at Amp. A no-cost tier, Amp Free, arrived in October 2025, first ad-supported and then ad-free from March 2026. On December 2, 2025 Amp spun out of Sourcegraph as the independent company Amp, Inc. (Amp Frontier Corporation), run by Sourcegraph co-founders Quinn Slack and Beyang Liu. In May 2026 the rebuilt CLI, Amp Neo, became simply Amp for everyone. The launch that matters most for LegCli is not the preview but the spinout: Amp went from a side project inside a 200-person enterprise company to a 21-person independent lab in under a year, and that constraint became the story.
Sources: https://rywalker.com/research/amp-sourcegraph, https://aitoolsforest.com/ai-tools/sourcegraph-amp/, https://www.beri.net/tools/amp-code

## What they did
- Launched as a manifesto first, a product second. Amp's first public page was an unbranded statement of intent rather than a feature list, and early coverage noted it took a second to tell it was Sourcegraph at all. The mystery made people talk about it before they could try it.
- Killed Cody to make room. Instead of running two products, Sourcegraph retired Cody Free and Pro in July 2025 and moved those users to Amp. The forced migration was the distribution channel: every Cody user became an Amp trial.
- Built the agent around parallel subagents with independent context windows. For a large task Amp spawns subagents, each with its own context window, working on different parts of the codebase at the same time, then merges the results. Named subagents like Oracle (second opinion) and Librarian (codebase search) became the product's signature, and users cite them as the reason Amp beats its rivals on hard tasks.
- Made the model choice invisible and the pricing transparent. Amp routes each task across frontier models from Anthropic, OpenAI, and Google, with modes named smart, deep, and rush, and the user never picks a model. Usage is billed at the model providers' cost with zero markup, and the free tier gives $10 a day in model credits.
- Put the context steering in a file developers already own. Amp reads AGENTS.md files, @-file mentions, and thread references to steer context, and its execute mode (`amp -x`) with streaming JSON output made it scriptable from CI and other tools.
- Turned a legal constraint into a brand. The spinout barred new hiring and option grants for about a year, pinning the team at 21 people. Slack told that story in public, a 21-person company replacing Jira, PMs, support tickets, and the CRM with agent-driven workflows, and the constraint became the proof of the product.
- Shipped a handoff feature, then removed it. Early Amp had an explicit handoff that users said beat compaction, and the May 2026 Neo rebuild replaced it with a compaction-first design the team presented as eliminating the need for manual handoffs. Users noticed the removal and named it in public threads.
  Source: https://www.harness-hub.org/startups/amp, https://devthrottle.com/coding-agents/amp

## What worked
- Amp passed $100 million in annual recurring revenue with a team of 21 people and is profitable, according to CEO Quinn Slack in a talk published November 25, 2026. The figure is company-reported and not independently verified.
  Source: https://www.arr.club/signal/amp-passed-100m-arr-with-21-people-profitable
- The short-lived ad-supported free tier reached a $10M+ annual run rate before Amp shut the ads off in March 2026, which showed the free tier alone was a real business line, not a loss leader.
  Source: https://rywalker.com/research/amp-sourcegraph
- Power users rate it the best agent on output quality. On the Hacker News spinout thread, the recurring verdict was "still on top, costs more, but has the best results," with the Oracle and Librarian subagents named as the gap over Claude Code and Codex. One user reported their company spending over $1,000 a month per person on Amp.
  Source: https://news.ycombinator.com/item?id=46124649
- The spinout announcement itself became a launch moment. Amp, Inc. was announced on December 2, 2025 with the founders' names on it, and the Hacker News thread turned into an extended public review, praise and price complaints included, that did more positioning work than any press release.
  Source: https://news.ycombinator.com/item?id=46124649
- The $10-a-day free allowance made real evaluation free. Unlike a 14-day trial, a daily allowance lets a developer run real tasks every day, which is why the loudest complaint is cost, not capability. A product whose worst review is "too expensive to use as much as I want" has a demand problem in reverse.

## What did not work
- Cost is the most common complaint in every community thread. Usage-based pricing on frontier models at cost adds up fast, and users report burning $5, $10, then $20 in a single session before they could judge the product fairly. Several power users who called Amp their primary workhorse switched to cheaper setups because the meter made them nervous.
  Source: https://news.ycombinator.com/item?id=46124649
- The product has moved under its users three times in under two years: Cody's plans killed, the December 2025 spinout, the May 2026 Neo rebuild with renamed npm packages (`@sourcegraph/amp` to `@ampcode/cli`), plus the February 2026 discontinuation of the VS Code and Cursor extensions, switched off March 5, 2026. Cody users already lost their plans once, so every change reads as another rug pull risk.
  Source: https://rubinlake.com/en/technology-radar/developer-ai-and-delivery/sourcegraph-amp
- Removing the handoff feature handed LegCli its opening. The Neo rebuild's compaction-first design "eliminates the need for manual handoffs," according to the team's framing, but users who had the old handoff named its removal as a loss. Compaction and handoff are not the same job: one compresses a session in place, the other moves its decisions somewhere else.
  Source: https://www.harness-hub.org/startups/amp, https://devthrottle.com/coding-agents/amp
- No published benchmark discipline. Amp does not ship a disclosed-methodology accuracy score such as SWE-bench Verified, and the team says it does not rely on formal quantified benchmarks, using qualitative internal testing instead. That leaves its quality claims as vibes and testimonials, which work on HN and fail in enterprise procurement.
  Source: https://aitoolsforest.com/ai-tools/sourcegraph-amp/
- The free tier kept changing. Ads on, ads off in March 2026, daily allowances paused or reduced for less-active users later in 2026. A free tier that moves is a free tier users stop planning around.
  Source: https://rywalker.com/research/amp-sourcegraph

## Takeaways for LegCli
- Amp is the clearest proof that handoff is a real feature users miss when it disappears. Its own users named the removed handoff as a loss, and the replacement, compaction, does a different job. LegCli should quote that gap directly: compaction keeps a session going, handoff moves it somewhere new. Amp's users are the audience.
- Steal the subagent framing, not the subagent feature. Amp's pitch is parallel subagents with independent context windows. LegCli's pitch is the missing piece of that picture: when one of those windows fills up, or when the work moves to a different agent, the bundle carries the decisions across. Amp sells more windows; LegCli sells the door between them.
- Copy the transparent pricing, in miniature. Amp's zero-markup, pay-at-cost model is trusted because the user can see the math. LegCli's $79 one-time price is the same move at indie scale: one number, no meter, no subscription. Say it in the same plain way Amp says its pricing.
- A daily allowance beats a trial window. Amp Free's $10 a day let developers evaluate on real work, every day, and the complaint became cost rather than capability. LegCli cannot give away model credits, but it can give away a sample handoff bundle, inspectable in the browser with zero install, so the evaluation is just as frictionless.
- Name the constraint that proves the product. Amp turned a 21-person hiring freeze into its founding story, and the $100M ARR number landed because the constraint made it believable. LegCli's constraint is the opposite direction, one person, one tool, one job, and that is the same move: the smaller the team, the sharper the claim.
- Watch the churn surface. Amp removed features its users liked (Amp Tab, editor extensions, handoff) and renamed its packages in its first year. Every removal is a user looking for a replacement. LegCli should track Amp's changelog the way it tracks Claude Code's: each removed capability is a wedge to name on the landing page.
