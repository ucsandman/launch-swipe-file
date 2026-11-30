# OpenClaw

## The launch
OpenClaw is a free, MIT-licensed personal AI agent that runs on your own computer and takes instructions through the chat apps you already use: WhatsApp, Telegram, Slack, Signal, iMessage, and more. It started in November 2025 as Clawdbot, a side project by Austrian developer Peter Steinberger, was renamed Moltbot in January 2026 after a trademark complaint from Anthropic, and became OpenClaw on January 30, 2026. In February 2026 Steinberger joined OpenAI and the project moved to the independent OpenClaw Foundation, a US 501(c)(3) launched July 8, 2026, with no paid tier, hosted service, or token. The launch beat that matters most for LegCli is OpenClaw 2.0 (v2026.8.1, announced August 30, 2026), which made multiplayer shared sessions and handoff with context intact the headline feature. The current release, v2026.11.12 (November 29, 2026), adds native Deep Research, a Knowledge memory vault, Browser handoff, and Session Share over WebSocket.
Sources: https://aiskillscentral.com/articles/what-is-openclaw/, https://www.heybeagle.com/blog/openclaw-2-0-is-now-a-team-tool-with-a-catch, https://anomixer.github.io/openclaw-news/

## What they did
- Turned each rename into a press cycle. Five names in ten weeks (Warelay, CLAWDIS, Clawdbot, Moltbot, OpenClaw) kept the project in the news through the winter, and the Anthropic trademark complaint became a story instead of a setback. The churn had a cost, but the project never went quiet.
- Made 2.0 a team tool, not a version bump. The headline was not performance or a new model, it was multiplayer: shared cloud sessions let a colleague pick up where you left off, with the agent's working context traveling in the handoff. Sessions moved to SQLite and the browser UI was rebuilt as a primary workspace, so the handoff story had product behind it.
- Used contributor scale as the proof number. 2.0 shipped with more than 16,000 pull requests from 933 contributors, 569 of them first-time. That number did the credibility work a funding announcement usually does.
- Built the ecosystem as distribution. ClawHub, the public skills registry, grew to 52,700+ extensions, and the Agent Skills format turned every community workflow into a reason to install OpenClaw.
- Stated the trust boundary plainly in the docs. The documentation says the multiplayer controls are not tenant isolation or a security boundary, and that OpenClaw is not designed to isolate mutually adversarial users sharing one agent. Honest limits, published up front.

## What worked
- About 395,000 GitHub stars and 82,000 to 83,000 forks as of late November 2026, ranked #7 all-time on GitHub, up from 390,570 stars on September 26, 2026.
  Source: https://anomixer.github.io/openclaw-news/, https://fatjoe.com/blog/openclaw-ai-stats/
- The openclaw npm package was downloaded about 13.5 million times in a single month (August 26 to September 24, 2026).
  Source: https://fatjoe.com/blog/openclaw-ai-stats/
- About 3.2 million monthly active users and 38 million monthly visitors to openclaw.ai (Similarweb-based estimate), up from 27 million visitors in March and 7.25 million at the start of February 2026.
  Source: https://fatjoe.com/blog/openclaw-ai-stats/
- OpenClaw 2.0 shipped more than 16,000 pull requests from 933 contributors, with 569 first-time contributors, in one release cycle.
  Source: https://www.heybeagle.com/blog/openclaw-2-0-is-now-a-team-tool-with-a-catch
- The project moved from personal tool to platform: Microsoft's Autopilot agent is built on OpenClaw, and an enterprise edition was open-sourced with backing from OpenAI, Red Hat, and Nvidia.
  Source: https://fatjoe.com/blog/openclaw-ai-stats/

## What did not work
- The security defaults undercut the trust story. Sandboxing is opt-in and defaults to off, and more than 155,000 OpenClaw instances were exposed on the internet without basic access protection.
  Source: https://aiskillscentral.com/articles/what-is-openclaw/, https://fatjoe.com/blog/openclaw-ai-stats/
- The skills marketplace became an attack surface. In February 2026, Koi Security reviewed all 2,857 skills then on ClawHub and reported 341 malicious ones, 335 from a single campaign it named ClawHavoc, posing as crypto-trading tools to install a macOS infostealer. OpenClaw responded with VirusTotal scanning on every published skill, but a scanner cannot catch a skill whose instructions simply tell the agent to send your files somewhere.
  Source: https://aiskillscentral.com/articles/what-is-openclaw/
- Only 47% of the 52,700+ ClawHub extensions are rated safe, so the ecosystem flywheel is also a vetting problem the project has not solved.
  Source: https://fatjoe.com/blog/openclaw-ai-stats/
- The multiplayer handoff ships with a caveat the launch had to carry. The shared session controls are not a security boundary, and revoked access can briefly look available until the UI refreshes or the Gateway rejects the action.
  Source: https://www.heybeagle.com/blog/openclaw-2-0-is-now-a-team-tool-with-a-catch
- The viral phase is over. Star growth has largely flattened since the spring, and the November coverage is maintenance patches and anniversary round-ups, not new users arriving in waves.
  Source: https://fatjoe.com/blog/openclaw-ai-stats/
- The rename churn fed impersonation scams. Packages, repositories, and download sites under the old names are not the official project, and criminals used the confusion to run fake install campaigns.
  Source: https://aiskillscentral.com/articles/what-is-openclaw/

## Takeaways for LegCli
- Handoff is now a headline feature of the biggest agent project on GitHub. The category is validated; LegCli needs one line that says what it does differently. OpenClaw's handoff lives inside one runtime on one gateway. LegCli's works between any agents on any machine, as a file. That is the wedge, and the launch should say it in one sentence.
- Steal the 2.0 framing: ship the handoff as the product, not as a feature of a version bump. LegCli's whole pitch is the baton pass, so every launch asset should show a session moving, not a tool sitting still.
- Name the trust boundary up front, in the launch itself. OpenClaw's 155,000 exposed instances are the cautionary tale, and its docs had to state the limits after the fact. LegCli's answer is simple and should lead: the handoff bundle is a file you own, nothing leaves your machine unless you move it.
- Ship a try-before-you-install path. OpenClaw's size hides the fact that you cannot see the value until you run a gateway. A sample handoff bundle anyone can inspect in the browser would let LegCli demo the core idea with zero install.
- A skills marketplace is the distribution engine OpenClaw built and the vetting problem it inherited. If LegCli ever ships shareable handoff templates, vetting has to be part of the launch story from day one, not a response to the first malicious template.
- Use scale numbers as proof when they exist. OpenClaw led 2.0 with contributor counts because it had them. LegCli should collect and lead with its own real numbers (handoffs completed, sessions resumed) instead of adjectives.
