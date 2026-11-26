# Beacon

## The launch
On November 2, 2026, Beacon by Asymptote Labs launched on Product Hunt and finished #1 Product of the Day and #1 of the Week. Beacon is an open-source, self-improving memory layer for AI coding agents: it records agent sessions across Claude Code, Cursor, Codex, OpenCode, and 20+ other harnesses, normalizes them into one OpenTelemetry-based event model, and turns useful workflows, corrections, and debugging patterns into reusable skills that future agents can retrieve through MCP or Agent Skills. The launch was paired with a funding announcement: a $5.5M seed round. The local endpoint is MIT licensed and local-first, with a hosted Beacon Cloud on top. Free plan is $0 forever; Pro is $20 a month ($15 billed annually).
Sources: https://www.producthunt.com/p/asymptotelabs/we-raised-5-5m-to-build-beacon-yesterday-it-hit-1-on-product-hunt, https://github.com/Asymptote-Labs/agent-beacon, https://unboxedai.tech/articles/beacon-ai-review/

## What they did
- Launched the funding and the product on the same beat. The seed announcement and the Product Hunt launch ran together, so the $5.5M number did the credibility work that a new open-source project usually has to earn over months. One story, two proofs.
- Named the pain every multi-agent developer already feels. "A problem solved by one agent shouldn't need to be learned from scratch by another" is the one-line README hook, and the whole launch is that sentence with evidence attached.
- Made the install the demo. The quick start is one prompt pasted into your coding agent ("Read https://beacon.sh/start.md then set me up on Beacon"), and the agent installs Beacon for you. The product onboards itself through the very workflow it improves.
- Built a human review step into the core loop. Extracted knowledge becomes a draft skill a person approves before any agent reuses it. That single design choice answers the trust objection (bad memory compounding) before anyone asks it.
- Shipped the security story as a feature, not a footnote. Findings flag risky agent behavior like leaked secrets, and the local-first design keeps traces in durable JSONL on your machine unless you confirm a cloud destination.
- Kept the open-source core genuinely open. MIT license, local dashboard, no harness lock-in, and the README says plainly that your session history belongs to you, not the harness.

## What worked
- 435 upvotes and 81 comments on Product Hunt, #1 Product of the Day on November 2, 2026 and #1 of the Week for Week 45.
  Source: https://www.hunted.space/dashboard/asymptotelabs
- Over 3,200 GitHub stars within a day of launch, growing to 3,604 stars and 329 forks by November 26, 2026, on a repo that dates to May 2026.
  Source: https://github.com/Asymptote-Labs/agent-beacon
- The launch spread because the pain is universal and the fix is one sentence: a fix learned in Claude Code becomes context in Cursor the next day. Round-ups and reviews picked it up the same week, and the "agents that get better over time" framing traveled on its own.
  Source: https://www.besthunt.ai/data-studies/monthly-software-updates

## What did not work
- The free cloud account shows nothing until you install a local endpoint. A hands-on reviewer who signed up on November 13 found every dashboard page blocked by a mandatory three-step setup dialog with no close button and no sample data, so the web app alone is unusable. The launch never offered a way to see the value before installing software.
  Source: https://unboxedai.tech/articles/beacon-ai-review/
- The headline features sit behind Pro. Agent-saved memories and generated skills cost $20 a month, so the free tier is session search only. The launch pitch is memory, but the free product is mostly a viewer.
  Source: https://unboxedai.tech/articles/beacon-ai-review/
- The terms created a trust wrinkle the launch never addressed. Session content may be used for research and model training by default unless you opt out within 30 days. For a product whose whole pitch is "your history belongs to you," that default is a mismatch worth naming early.
  Source: https://unboxedai.tech/articles/beacon-ai-review/

## Takeaways for LegCli
- Beacon is the closest adjacent launch to LegCli, and the contrast is the positioning. Beacon carries memory forward across agents over time; LegCli carries a session forward across agents and machines at the moment of handoff. Beacon is the long memory, LegCli is the live baton pass. The launch should say that difference in one line.
- Pair the launch with a credibility event when you have one. Beacon's seed announcement did the heavy lifting on trust. LegCli's equivalent is the hackathon result or a real user story, not a funding number it does not have.
- Make the install the demo. Beacon's one-prompt setup lets the agent install itself. LegCli's install should be equally self-evident: one command, and the first handoff is the demo.
- Ship a try-before-you-install path. Beacon's biggest launch weakness was an empty dashboard behind a mandatory install. LegCli should offer a sample handoff bundle anyone can inspect in the browser before installing anything.
- Name the trust boundary in the launch itself. Beacon let a reviewer discover the training opt-out in the terms. LegCli should state its own data boundary up front: the handoff bundle is a file you own, nothing leaves your machine unless you move it.
