### Saeed Aghaee

I am a software engineer, currently working on agentic AI. Fifteen years
building systems, eight of them in regulated financial services.

My focus is the layer that decides whether an AI agent's output is allowed to
act.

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

Day to day that means Bedrock AgentCore, LangGraph, multi-agent orchestration
in production, and a deterministic release gate in front of it rather than a
second model as judge.

I write about the same problem I design around. [The case that started
AgentVerity](https://mrwersa.medium.com/introducing-agentverity-what-does-a-green-agent-test-prove-fa6ebbfda2d3)
was a small routing workflow where a fully passing evaluation still hid a
decision that changed between runs. When is a result trustworthy enough to
become the baseline everything after it is judged against? That question shapes
the architecture as much as the tooling.

### Before this

My PhD at USI Lugano, 2010 to 2014, sat between software engineering and
human-computer interaction, and I built rather than only studied. The system
was [NaturalMash](https://www.youtube.com/watch?v=RHbdFQLIUxU): a web
environment where non-programmers built working applications by writing
something close to English, with the result live on screen as they typed. Four
years went into the grammar, the parser and the disambiguation.

A language model now does that input half in a prompt, and does it better than
my grammar ever did. What I had wrong was which half was hard. Getting the
intent in was never the problem. Letting someone judge whether what came back
was right is the problem, and NaturalMash gave that away for free because the
output was visible. Prompting removed the input difficulty and quietly took the
feedback loop with it.

The three tools above are that feedback loop, rebuilt for agents.

London. [Scholar](https://scholar.google.co.uk/citations?user=GLe8YKoAAAAJ) ·
[Medium](https://mrwersa.medium.com/).
