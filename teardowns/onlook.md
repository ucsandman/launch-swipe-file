# Onlook

## The launch
On November 19, 2026, Onlook (YC W25) relaunched on Hacker News as an open-source agentic design tool. Onlook is an Electron desktop app that runs your own Git repo's dev server on an infinite canvas and lets you design directly in code through your own Claude Code or ChatGPT/Codex agent. The relaunch is a pivot story: the product was rebuilt as an agentic design tool and open-sourced to the community, pitched as an open alternative to Figma, v0, and Replit Agent, local-first with an Apache 2.0 license.
Sources: https://proomt.com/item/launch-hn-onlook-yc-w25-an-open-source-developer-tool-for-designers-3a744162-1d16-466a-a8c3-a01651b4144c, https://agihunt.info/en/p/1a1f4c23d373ef17649199c3876

## What they did
- Relaunched with a move, not a feature. The story was "we rebuilt it and gave it away": a closed product becoming open source is a news event in itself, and it earned a Launch HN slot with the YC badge attached.
- Led with the existing user base as proof. The launch carried "25,000+ users, 100+ contributors, and two #1 GitHub trending runs" up front, so the open-source pivot read as confidence, not a retreat.
- Made the demo the real repo. Onlook runs your project's own dev server and shows live frames on a canvas, so designs edit the real codebase rather than a mockup. Every change lands as a reviewable PR, which is the whole trust story in one sentence.
- Refused to ship their own model. Onlook hands requests to the user's connected Claude Code or ChatGPT/Codex account and extends through MCP connectors. No model bill, no vendor lock-in, no "yet another subscription" objection.
- Worked on a Git worktree copy so the original folder is never touched, and exports artifacts to HTML, PNG, JPEG, or PDF. The safety story is structural, not a promise.

## What worked
- 408 points and 82 comments on Hacker News for the Launch HN post, November 19-20, 2026.
  Source: https://proomt.com/item/launch-hn-onlook-yc-w25-an-open-source-developer-tool-for-designers-3a744162-1d16-466a-a8c3-a01651b4144c
- Backed by 25,000+ users and 100+ contributors, with two #1 GitHub trending runs before the relaunch.
  Source: https://agihunt.info/en/p/1a1f4c23d373ef17649199c3876
- The pivot framing traveled: "open-sources agentic design tool" is a headline that writes itself, and the local-first, bring-your-own-agent angle hit the exact week developers were arguing about agent lock-in.

## What did not work
- Telemetry is on by default in the official build and only off for source builds unless accepted. For a launch whose pitch is "your code never leaves your machine," a default-on telemetry flag is a trust wrinkle a skeptical HN commenter will find first.
  Source: https://proomt.com/item/launch-hn-onlook-yc-w25-an-open-source-developer-tool-for-designers-3a744162-1d16-466a-a8c3-a01651b4144c

## Takeaways for LegCli
- A pivot is a launch if you frame it as one. Onlook did not ship a new version, it changed the deal: open source, local-first, bring your own agent. LegCli has a similar move available any time it changes who owns the session data.
- Lead with the numbers you already have. Onlook's 25,000 users and two trending runs did the credibility work before anyone read the feature list. LegCli should lead its launch with its strongest real number, even if that number is hackathon placement or a user story.
- Bring your own model is a pricing strategy, not just a feature. Onlook dodged the subscription objection entirely by using the agent the user already pays for. LegCli already does this by design; say it in the launch, not just the docs.
- Make the safety story structural. Onlook works on a worktree copy, so "we never touch your folder" is architecture, not a promise. LegCli's equivalent is the handoff bundle being a file the user owns; put that in the headline, not the FAQ.
