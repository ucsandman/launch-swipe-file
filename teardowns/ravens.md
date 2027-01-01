# Ravens

## The launch
Ravens launched on Show HN on December 25, 2026 with the title "Start a task in one AI, pick it up in another." It is a free shared inbox for AIs: tell Muse, Claude Code, Codex, or Antigravity to "send me a raven" and it saves a brief of what you worked out. Later, on any machine, say "continue my latest raven" and the next AI picks up.
Sources: https://news.ycombinato.com/item?id=51047293, https://daily.rclabs.in/i/show-hn-ravens-start-a-task-in-one-ai-pick-it-up-in-another-72a3e5

## What they did
- Named the verb, not the format. The product is a noun you can say in a sentence: send a raven, do raven #4, check my ravens. No CLI flags to memorize in the pitch.
- Made the demo accountless. The Show HN post tells readers to have an AI read the try page and send a test raven, with a 1-hour link anyone holding it can open. Trial before signup.
  Source: https://ravens.run/try
- Sold the pain in the author's own words: switching between Claude Code, Codex, Antigravity, and Muse, and re-explaining work each time. One builder, one annoyance, no market sizing.
- Answered the trust objection up front: private by default, self-only dispatch unless both sides opt in, optional client-side encryption with age, burn-on-read for sensitive briefs, no ads, no tiers, no prompt training.
- Priced at zero and said why: a side project from Minotaur Capital that costs almost nothing to run on Cloudflare Workers and D1. Free reads as credible because the cost story is stated.

## What worked
- No public traction numbers were stated in the launch post itself, so none are claimed here. The verifiable artifact is the launch format: a working try link inside the Show HN post, usable in under a minute with an AI the reader already has open.
- The hook is instantly legible to anyone running two agents. "Start it in one AI. Finish it in another." needs no category education.

## Takeaways for LegCli
- This is a direct competitor in session handoff, arriving free. LegCli cannot win on "handoff exists." It has to win on what the bundle contains: decisions, dead ends, ruled-out approaches, and ranked next steps, verified locally, versus a brief the sending AI wrote about itself.
- Steal the accountless demo. A try link that produces a real handoff bundle from a sample session, before install or payment, beats a landing page describing one.
- Steal the verb. Ravens gave users a sentence to say. LegCli needs its equivalent one-liner for the moment of hitting a limit, usable inside the dying session.
- Name the trust contrast plainly: hosted inbox with optional encryption versus local files that never leave the machine unless the user moves them. For code work, local-first is a feature worth pricing.
- Free side project is also the warning: if handoff becomes a free utility, the paid product must be the quality and reliability layer, not the transport.
