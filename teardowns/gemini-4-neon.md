# Gemini 4 Neon

## The launch
On November 18, 2026, Google introduced Gemini 4 Neon, the mid-tier model in the Gemini 4 family, adapted from Gemini 4 Carbon and pitched as frontier-level reasoning at Flash speeds. It rolled out the same day in the Gemini API (paid tier), Google AI Studio, the Gemini app for Pro and Ultra subscribers, Google Antigravity, and Gemini for business. It replaces Argon and Gemini 3.1 Pro in the model picker.
Sources: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/?ref=implicator.ai, https://9to5google.com/2026/11/18/gemini-4-neon-announcement/

## What they did
- Shipped the model everywhere on day one. API, Studio, app, Antigravity, and business surfaces all got Neon simultaneously, so no developer had to wait for their surface.
- Led with two index rankings, not a spec sheet. #3 overall on the Artificial Analysis Intelligence Index (61 at xhigh thinking) and #1 on the Coding Agent Index (58.6) give buyers a one-line comparison against every rival.
- Priced the middle tier as a trade, not a compromise. $3 per million input tokens and $15 per million output tokens, with cached input at $0.15, flat across the full 1M-token window.
- Framed it as a handoff pattern. Google's own guide shows Neon planning and verifying a task, then passing work to Hydrogen subagents for lower-latency execution: the flagship thinks, the cheap model acts.
- Kept the migration to one string. Switching from Carbon, Argon, or Hydrogen means changing the model ID to gemini-4-neon, with no request schema changes.

## What worked
- #1 overall on the Artificial Analysis Coding Agent Index (58.6), with 65.2% on Terminal-Bench 4.1 and 46.2% on FrontierCode 2.0 at the default high setting.
  Source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/?ref=implicator.ai
- #2 on steerability (adapting cleanly to mid-task user corrections) on the new Agent Arena Index.
  Source: https://9to5google.com/2026/11/18/gemini-4-neon-announcement/
- The "Carbon quality at Flash speeds" framing gave every outlet the same headline, and the model picker cleanup (Argon and 3.1 Pro retired the same day) made the launch feel like a simplification, not an addition.
  Source: https://9to5google.com/2026/11/18/gemini-4-neon-announcement/

## Takeaways for LegCli
- Ship everywhere on day one. A launch that lands in one surface and promises the rest later loses the first-day wave; LegCli's launch should cover its install paths together.
- One index ranking beats ten benchmarks. LegCli needs a single comparable number for its launch, even if it is self-measured, like minutes of context restored per handoff.
- Name the handoff pattern inside your own product. Google shows Neon planning and Hydrogen executing; LegCli is the handoff layer that makes that pattern work across sessions.
- A one-string migration is a distribution strategy. If switching costs one line, every existing user is a launch-day adopter.
