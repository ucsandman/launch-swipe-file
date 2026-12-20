# Grad

## The launch
Grad is an open-source post-training stack from Gradiated, a brand owned by PostHog, launched as a Show HN on December 14, 2026 pointing at its GitHub repo. It trains small task-specific models, 100M to 27B parameters, on the LLM traces a product already logs in production, then deploys them through a CLI, SDKs, self-hosting, or Gradiated's hosted service. It is MIT licensed and marked beta.
Sources: https://foundermag.co/launches/grad/, https://github.com/gradiated/grad

## What they did
- Led with the economic insult. The README claims a small model trained on the right context outperforms Astra and Fable on narrow tasks at often 100 to 1000 times lower cost and latency. That range is the headline, and it is the team's own claim with no benchmark shipped in the repo.
  Sources: https://github.com/gradiated/grad, https://fosspost.org/grad-debuts-as-an-open-source-post-training-stack-for-building-task-specific-models/
- Made the first run cheap and concrete. Install is one brew command, the quickstart trains a small model on a sample dataset with a live loss curve, and the plan flag prints configuration and estimated cost before money is spent, with a max-cost ceiling on the job.
  Sources: https://aibacon.net/posts/posthog-gradiated-grad-open-source-post-training-dec-15.html, https://glonce.com/grad-launches-open-source-post-training-stack-for/
- Shipped recipes, not primitives. Three recipes work today: a Router that picks the cheapest model meeting a quality bar, a DecisionModel for calibrated choices and scores, and plain SFT. Five more are labeled coming soon, so the roadmap is visible without pretending it shipped.
  Source: https://aibacon.net/posts/posthog-gradiated-grad-open-source-post-training-dec-15.html
- Kept ownership in the pitch. Run it locally, self-host on Kubernetes, or use the hosted service; you keep your data and own your models, and can serve them yourself. The free stack is the distribution, hosting is the business.
  Source: https://github.com/gradiated/grad
- Published the failure first. A month-old postmortem described their first SFT experiment failing to beat the base model, and coverage treated that honesty as the most useful document in the launch.
  Source: https://aibacon.net/posts/posthog-gradiated-grad-open-source-post-training-dec-15.html

## What worked
- The Show HN reached the front page. One tracker recorded a score of 229 for the December 14 post, and launch coverage a day later put it around 166 to 170 points while it was still climbing.
  Sources: https://news.gcombinator.com/item?id=50893397&raw=1, https://foundermag.co/launches/grad/
- The repo had substance behind the post: about 590 stars and version 0.4.2 at the time of the first write-up, with 0.5.0 shipped the next day. Launch week looked like a working project, not a landing page.
  Sources: https://foundermag.co/launches/grad/, https://fosspost.org/grad-debuts-as-an-open-source-post-training-stack-for-building-task-specific-models/
- The narrow-job framing gave readers an immediate use case: routing, safety classification, structured decisions. Nobody had to imagine what a task-specific model is for.
  Source: https://foundermag.co/launches/grad/
- The caveats were part of the coverage, not a correction after it: beta APIs that may change, five of eight recipes unshipped, no data-cleaning or eval story yet, and self-reported performance. Naming limits early kept the thread technical instead of adversarial.
  Sources: https://aibacon.net/posts/posthog-gradiated-grad-open-source-post-training-dec-15.html, https://fosspost.org/grad-debuts-as-an-open-source-post-training-stack-for-building-task-specific-models/

## Takeaways for LegCli
- Steal the plan-before-you-pay move. Grad prints estimated cost before a training run. LegCli can print exactly what a handoff bundle contains, decisions, dead ends, next steps, before the next agent consumes it. A preview of the artifact is the demo.
- One install command and a two-minute first success is the Show HN bar. The LegCli post should open with the install and a real limit-hit handoff, not with architecture.
- Publish a failure postmortem alongside the launch. Grad's failed experiment bought credibility its benchmark claim could not. A post about a handoff that lost context, and what changed, is worth more than a feature list.
- Label the roadmap honestly. Three recipes shipped, five coming soon, stated in the README. LegCli should do the same split instead of implying every agent and every surface is equally supported today.
