# Inferrax

## The launch
Inferrax launched on Show HN on December 23, 2026, one day after its repo was created: an open-source (MIT) LLM inference engine in Rust and Metal 4.1 for Apple Silicon that runs a 95B-parameter MoE model in about 23 GiB of unified memory, with no Python, no MLX runtime, and no llama.cpp. The Show HN title carried the whole pitch: "Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB."
Sources: https://news.ycombinator.com/item?id=51022963, https://startupcorners.com/digest/wedge-ideas-digest-2026-W52

## What they did
- Led with one impossible-sounding number pair. A 95B-A7B checkpoint is 46.55 GiB on disk and takes 42.62 GiB plus 5.2 GiB of swap under Apple MLX; Inferrax hosts it in 23.19 GiB peak with zero swap, fitting 32 to 36 GiB M5 Pro Macs that MLX locks out entirely.
- Published the receipts in the repo: BENCHMARKS.md with hardware (M5 Max, 64 GiB, macOS 27.3), methodology, a reproduction script, and the exact memory breakdown (2.27 GiB shared weights, 19.00 GiB expert slab pool, 1.92 GiB KV and arenas).
- Explained the mechanism in one insight: each token activates only 10 of 512 routed experts, so bounded selective residency (an SLRU expert cache) beats loading everything. The design choice HN praised was the cache policy, not the headline.
- Answered pushback with code the same week. When HN demanded quantization quality numbers, the author shipped commit 97356ec adding a KL-divergence example and restored native precision as the default, making quantization opt-in.
- Made it usable inside existing workflows: OpenAI and Anthropic compatible server endpoints, so Claude Code can point at it with ANTHROPIC_BASE_URL.

## What worked
- 336 HN points and 108 comments; the repo reached about 770 stars and 57 forks within days of the December 22 creation.
  Source: https://innovative-production.jp/en/news/inferrax-rust-metal-4-1-95b-moe-in-23gb-slru-mxfp4-dflash2-2026
- The benchmark claim was auditable, and auditors showed up: at least one independent write-up re-derived the 23.19 GiB figure from the flags and confirmed the arithmetic, caveats included. Scrutiny became distribution.
- Timing rode a fresh model release: the Mistral 5 95B-A7B preview landed December 16, and Inferrax was the tool that made it fit on a laptop a week later.

## Takeaways for LegCli
- One number pair can carry a launch. LegCli's equivalent is a measured before/after: minutes to re-explain context after a limit hit versus seconds to resume from a handoff bundle. Measure it, publish the methodology, put it in the title.
- Ship the receipts file. A BENCHMARKS.md-style artifact with reproduction steps turns skeptics into auditors, and auditors into coverage. LegCli should publish its handoff-fidelity test the same way.
- Answer the hardest comment with a commit, fast. The KLD response converted the thread's main objection into proof of seriousness. Plan the likely objection before launch and have the fix branch ready.
- Ride a fresh release. Inferrax launched into demand created by a model drop seven days earlier. LegCli beats should time to agent releases, limit changes, and pricing changes that make session death hurt more.
- Compatibility endpoints are a launch feature. "Point your existing tool at it" beats "adopt our stack." LegCli's equivalent: handoffs readable by every agent the user already runs, stated in the first paragraph.
