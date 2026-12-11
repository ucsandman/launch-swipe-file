# Grok Build Multiplayer Cloud Agents

## The launch
On 7 December 2026 Grok Build, the rebranded Cursor, shipped multiplayer Cloud Agents via a changelog titled "Multiplayer Agents Everywhere You Work". Any teammate can mention @build in Slack, Microsoft Teams, Jira, Linear or GitHub and steer a running agent.
Source: https://dev.to/paullovelace/grok-build-makes-cloud-agents-multiplayer-steer-your-coding-agent-from-slack-teams-jira-linear-p7f

## What they did
- Sequenced the rebrand into the feature. Cursor became Grok Build on 30 November, teams were told 5 December to swap @cursor for @build, and the 7 December deadline turned out to be the multiplayer launch.
- Put steering where conversation already is. No separate dashboard; the mention in the thread, epic or pull request is the interface.
- Answered the two team objections in the design. Each steer uses the steering teammate's own auth, approvals, commit credit and billing. Shared agents run under team-owned service accounts so no personal secrets load onto the machine.
- Framed it as a category change: the coding agent stopped being a solo tool and became a team one.
Source: https://dev.to/paullovelace/grok-build-makes-cloud-agents-multiplayer-steer-your-coding-agent-from-slack-teams-jira-linear-p7f

## What worked
- No adoption numbers were publicly stated in the coverage read. Plan gating and metering for simultaneous steering were explicitly unclear.
  Source: https://dev.to/paullovelace/grok-build-makes-cloud-agents-multiplayer-steer-your-coding-agent-from-slack-teams-jira-linear-p7f
- The launch read as a product step, not a feature list, because billing-to-steerer and service accounts removed the reasons a team lead would say no.
  Source: https://dev.to/paullovelace/grok-build-makes-cloud-agents-multiplayer-steer-your-coding-agent-from-slack-teams-jira-linear-p7f

## Takeaways for LegCli
- A forced migration can be the launch beat. The @cursor to @build swap created a deadline every team had to act on; LegCli can borrow deadline mechanics without a rebrand, for example a version sunset with a clear swap date.
- Name who pays and who gets credit. Multiplayer anything dies on billing ambiguity; LegCli team-tier copy should state it in one line.
- Shared sessions raise the handoff stakes. When a second person steers, context has to travel with the session. That is LegCli's bundle, pitched to teams instead of solo devs.
- Ship the objection answers in the announcement, not the FAQ. Grok Build led with auth and secrets design.
