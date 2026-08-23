### Saeed Aghaee

I work on the layer that decides whether an AI agent's output is allowed to act.

Getting an agent to do something useful takes a weekend. Getting permission to
let it act unattended, in a business that has auditors, is the actual project.
Three small tools, one question each:

**[AgentVerity](https://github.com/mrwersa/agentverity)** — *would this pass
again?* Qualifies repeated agent decisions before they are frozen as regression
baselines. A single passing run on a sampled model is one draw, not evidence.

**[AgentMandate](https://github.com/mrwersa/agentmandate)** — *what is it
actually allowed to do?* Finds the limits an agent can slip past by combining
individually permitted actions, and flags releases that widen its reach.

**[agent-release-gate](https://github.com/mrwersa/agent-release-gate)** —
*should this release ship?* A worked example wiring both into seven checks and
one exit code, on an agent that moves money. Runs offline, no API key.

Day to day: AI platform and agent engineering in regulated fintech. Bedrock
AgentCore, LangGraph, multi-agent orchestration in production, and a
deterministic release gate in front of it rather than a second model as judge.

London. Occasional [writing](https://mrwersa.medium.com/).
