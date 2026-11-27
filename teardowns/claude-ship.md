# Claude Ship

## The launch
On November 23, 2026, Anthropic launched Claude Ship, a set of Claude Code-based agents that carry a GitHub pull request from review through fixes to an approval decision. It bundles Code Review (now generally available) with two beta agents: PR Steward, which fixes failing CI checks, merge conflicts, and review feedback, and Claude Approvals, which approves changes that pass a policy the team writes as a file in the repo. It is available on Claude Team and Enterprise plans for GitHub repositories, billed on token usage.
Sources: https://www.infoworld.com/article/4252505/anthropic-launches-claude-ship-extending-ai-assisted-development-to-pull-request-approvals.html, https://www.theregister.com/ai-and-ml/2026/11/24/claude-ship-puts-ai-at-the-helm-of-pull-request-approvals/5311883, https://www.datastudios.org/post/claude-ship-pr-steward-claude-approvals-team-enterprise-10000-credits

## What they did
- Named the new bottleneck, not the new feature. The pitch is that AI-assisted coding moved the bottleneck from writing code to reviewing it, and the only way through is policy-based auto-approval. The launch is one sentence about where the work actually piles up.
- Split one scary job into three safe ones. Review, fix, and approve are three separate agents, each switchable on independently, in a recommended order: Code Review, then PR Steward, then Claude Approvals. Nobody has to swallow "the AI approves code" whole.
- Built the separation of powers into the product. The agent that changes code (PR Steward) is designed never to approve or merge; the agent that approves (Claude Approvals) never writes code. The same AI cannot fix a problem and then sign off on its own fix.
- Made trust a staged rollout, not a claim. Anthropic recommends enabling Claude Approvals in observe-only mode first to build confidence before making it a required check in branch protection. The launch sells the ramp, not just the endpoint.
- Priced the launch with a credit hook. Eligible Claude Enterprise organizations can claim at least $10,000 in Claude Ship credits by January 15, 2027, to be used within 30 days of claiming. A deadline on free credits is a launch-week forcing function.

## What worked
- Launch coverage landed the same day across Reuters, InfoWorld, The Register, and the trade press, all carrying the same three-agent structure and the same "approve button is the new frontier" framing. The split-into-three story was easy to retell accurately.
  Source: https://www.infoworld.com/article/4252505/anthropic-launches-claude-ship-extending-ai-assisted-development-to-pull-request-approvals.html
- A single developer entry point kept the story concrete: a new `/ship` command in Claude Code.
  Source: https://www.everydev.ai/p/news-claude-ship-claude-code-now-reviews-fixes-and-approves-pull-requests
- The policy file is the whole governance story in one artifact: `.claude/approvals.yml` on the default branch is all it takes to start. A config file as the activation step makes the feature feel adoptable in an afternoon.

## What did not work
- Anthropic's own caveat traveled with the launch: Claude Ship "uses AI and may miss bugs, security vulnerabilities, or other issues." Every write-up carried it, which caps how bold the launch could be.
  Source: https://www.theregister.com/ai-and-ml/2026/11/24/claude-ship-puts-ai-at-the-helm-of-pull-request-approvals/5311883
- Availability is narrow: Team and Enterprise plans only, GitHub only, and not available to organizations with HIPAA configuration, Zero Data Retention, or customer-managed encryption keys. The launch headline is universal; the fine print excludes a large slice of the audience that would want it most.
  Source: https://www.techmonitor.ai/news/anthropic-launches-claude-ship-beta-to-support-developer-workflows

## Takeaways for LegCli
- Split the scary job into stages. Claude Ship never asks anyone to trust "AI approves code" on day one; it offers observe mode, then enforcement. LegCli's handoff story has the same shape: preview the bundle, then hand off, then automate. Launch the stages, not the leap.
- Separation of powers is a positioning asset. Anthropic turned a safety constraint into the headline architecture. LegCli should name its own boundary the same way: the handoff file is yours, the next agent only reads what you hand it.
- A config file can be the whole activation story. `.claude/approvals.yml` is one file that turns the feature on. LegCli's equivalent is a single command that produces a handoff bundle; make that command the launch demo.
- Put a deadline on the free thing. The $10,000 credit claim deadline (January 15, 2027) gives enterprise buyers a reason to act this quarter. A launch-week window on any LegCli offer would do the same work at indie scale.
