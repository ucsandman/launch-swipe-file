# GoModel: the LiteLLM alternative that relaunched with receipts

## The launch
GoModel launched on Show HN on December 1, 2026: an open-source (MIT) AI gateway written in Go that puts 39 providers behind one OpenAI- and Anthropic-compatible endpoint, with routing, caching, automatic failover, budgets, audit logs, and an MCP proxy. It is a deliberate LiteLLM alternative, and the December post was a relaunch: GoModel first appeared on Show HN in April 2026 and came back with eight months of growth numbers.
Sources: https://thecontext.dev/en/briefing/2026-12-02/ and https://aiagentnews.io/stories/gomodel-open-source-ai-gateway-launches-as-a-self-hosted-litellm-alternative

## What they did
- Relaunched instead of launching. The December post led with what changed since April: an MCP proxy, guardrails, a plugin system, an Anthropic-compatible messages API, rate limits, and a LiteLLM config importer.
- Led every claim with a benchmark table against the named incumbent. Same AWS machine, mock model: 2.32 ms median latency vs LiteLLM's 79.16 ms, 4,350 sustained req/s vs 134, 82.5 MB peak RAM vs 2.3 GB, 19 MB image vs 663 MB.
- Made adoption a one-line change: apps keep their OpenAI or Anthropic SDKs and switch the base URL, so trying it costs minutes, not a migration.
- Shipped the proof as a try-it command in the coverage: `docker run -p 8080:8080 enterpilot/gomodel`, then open the admin dashboard at localhost:8080.
- Sold the boring virtue, lightness, as the whole story: a single static Go binary, SQLite by default growing to Postgres or MongoDB, no hosted plan to sign up for.

## What worked
- 54 points on Show HN on December 1, 2026, with the benchmark table doing the spreading: every briefing that covered it quoted the latency and throughput numbers.
  Source: https://thecontext.dev/en/briefing/2026-12-02/
- Over 145,000 Docker image pulls and 45+ contributors since April, the traction numbers the relaunch post led with, which turned a version bump into a launch story.
  Source: https://capylaunch.com/news/gomodel-an-open-source-ai-gateway-reports-growth-and-new-features-sinc
- The vendor-run benchmark held up as the headline even in skeptical coverage, which flagged the numbers as self-reported and still repeated them, because a reproducible same-machine comparison is easy to quote.
  Source: https://aiagentnews.io/stories/gomodel-open-source-ai-gateway-launches-as-a-self-hosted-litellm-alternative

## Takeaways for LegCli
- A relaunch with receipts beats a quiet version bump. If LegCli has usage numbers, contributor counts, or a before-and-after benchmark by launch week, lead with those and treat the release as a second launch.
- Benchmark against the named incumbent, on the same machine, and publish the method. Even skeptical readers repeat vendor numbers when the comparison is concrete and reproducible.
- Make the first try a one-line change. GoModel's base-URL swap is the gateway version of LegCli's install command: the shorter the path from reading to running, the more the launch spreads.
- Own a single boring virtue. "Lighter than LiteLLM" is not exciting, but it is memorable, verifiable, and exactly the claim a tired infra engineer repeats to a teammate.
