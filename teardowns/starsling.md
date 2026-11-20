# StarSling

## The launch
On November 17, 2026, Yonas and Daniel launched StarSling (YC P25) on Hacker News: fast GitHub Actions runners on Zen 5 machines with NVMe disks, unlimited concurrency, plus AI agents that open PRs to continuously improve your tests and workflows. The pitch is aimed squarely at the agent era: coding agents push PR volume several-fold, and CI becomes the bottleneck.
Sources: https://daily.rclabs.in/i/launch-hn-starsling-yc-p25-self-improving-ci-for-agent-volume-repos-35ca44, https://starsling.dev

## What they did
- Made the install a one-line diff. Swap `runs-on: ubuntu-latest` for `runs-on: starsling-ubuntu-26.04` and nothing else changes. The whole product is one changed line.
- Led with customer numbers, not their own benchmarks. Mastra's test suite went from 29m 56s to 5m 06s (p95), Better Auth E2E from 2m 22s to 1m 04s, Partcl queue time from 9.5 minutes to 35 seconds.
- Sold the second product as a free skill. Open-source agent skills (/ci-speedup, /ci-score, /ci-secure, /sling) run on your machine before you pay anything, and they hand your coding agent the evidence to fix slow CI.
- Priced the wedge in plain arithmetic. $0.008 per minute for a 4 vCPU runner, 33% cheaper than GitHub-hosted, per-second billing, queue time never billed, 2,000 free minutes in the first month.
- Named the enemy: agent PR volume. The launch post frames CI as the thing that breaks when agents write code faster than humans can review it, which makes the product feel inevitable rather than incremental.

## What worked
- 3M+ CI jobs run, with Mastra, Better Auth, and Partcl as named case studies on the homepage.
  Source: https://starsling.dev
- StarSling Disks: on Mastra's 4.5 GiB pnpm store, dependencies were ready in about 25 seconds, 4.5x faster than GitHub's actions/cache.
  Source: https://starsling.dev
- The Launch HN post carried the YC badge and a founder story ("we're Yonas and Daniel"), and the front-page placement put the one-line install in front of exactly the teams drowning in agent PRs.
  Source: https://daily.rclabs.in/i/launch-hn-starsling-yc-p25-self-improving-ci-for-agent-volume-repos-35ca44

## Takeaways for LegCli
- A one-line change is the strongest possible demo. LegCli's launch should open with its single install command and treat everything else as supporting detail.
- Customer numbers beat vendor benchmarks. One named team with a before and after time is worth a page of synthetic benchmarks.
- Give away a free skill that proves the paid product. LegCli could ship a free handoff health check that shows a team how much context its sessions lose, before asking for money.
- Name the shift that makes your product inevitable. StarSling rides agent PR volume; LegCli rides agent session volume. The launch should say the quiet part out loud.
