# Wiz Dev Companion

## The launch
Wiz launched Dev Companion in public preview on 10 December 2026 for Claude Code, Cursor, GitHub Copilot and OpenAI Codex. It checks code while the agent writes it and returns findings to the agent so fixes happen before a pull request.
Source: https://imtr.net/article/meet-wiz-dev-companion-security-that-works-inside-your-coding-agent-e653

## What they did
- Named the timing problem. PR and CI checks arrive after the agent session closed and its context is lost, so every finding means reopening, re-prompting and re-running CI.
- Moved the check inside the session. Background scanning watches file changes, findings pass to the agent between prompts, and blocking-policy violations stop the commit.
- Added a session-start briefing on critical existing issues in the engineer's own repositories, with remediation context the agent can use.
- Launched across four agent platforms at once, so the story is the category (security inside the agent), not one integration.
- Reused existing Wiz policies as the single source of truth, and stated two design principles: fast and seamless, no extra steps for developers.
Source: https://imtr.net/article/meet-wiz-dev-companion-security-that-works-inside-your-coding-agent-e653

## What worked
- No adoption, pricing or performance numbers were publicly stated in the coverage read; it is a public preview and reactions were not yet in.
  Source: https://imtr.net/article/meet-wiz-dev-companion-security-that-works-inside-your-coding-agent-e653
- The positioning puts PR-stage scanners on defense as too late, and frames a three-part portfolio (endpoint, supply chain, code) from one launch.
  Source: https://imtr.net/article/meet-wiz-dev-companion-security-that-works-inside-your-coding-agent-e653

## Takeaways for LegCli
- "After the session closes, the context is lost" is LegCli's problem statement, said by a security vendor. Quote the shape: anything that must survive the session has to be captured inside it.
- Launch across every agent at once. Four-platform support made Wiz look like infrastructure; LegCli should list every supported agent in the first line, not a compatibility page.
- No extra steps is the bar. If a handoff takes more than one command, it loses to tools that run between prompts automatically.
- Preview status did not hurt because the category claim was clear. Ship the claim early, GA later.
