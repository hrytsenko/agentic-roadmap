---
marp: true
theme: roadmap
lang: en
title: Agentic Roadmap
description: An opinionated roadmap for agentic engineering.
paginate: true
---

# Roadmap

The roadmap progresses from guiding agents to delegating to them. Each milestone covers one area and the matching level of each practice.

- **Guide agents.** Build with agents interactively, steering them with context and intent and checking each output.
- **Scale with agents.** Extend what agents can do, share it with the team, and give agents feedback on their own output.
- **Delegate to agents.** Run agents unattended in pipelines, monitor and verify their work, and coordinate agents on larger tasks.

---

<!-- _header: Guide -->

# Guide agents

Context engineering:

- Use instruction files to guide agents with project conventions.
- Use specification-driven development to steer agents with explicit intent.

Prompt evaluation:

- Detect drift in output quality with regression suites.
- Test resilience to prompt injection with adversarial inputs.

---

<!-- _header: Guide -->

# Build LLM applications

Topics:

- System instructions and conversations to steer model behavior across turns.
- Structured outputs to enable machine-to-machine integrations.
- Tool calling to trigger external actions and fetch live data.
- Guardrails and error handling to manage untrusted content and failed responses.

Infrastructure:

- Gateways to control access, budgets, and fallbacks across providers.
- Inference servers to run self-hosted models.

---

<!-- _header: Scale -->

# Scale with agents

Harness engineering:

- Share commands, skills, and hooks across the team to streamline workflows.
- Apply verification gates and regression checks to validate agent changes.

Workflow evaluation:

- Grade multi-step workflow outcomes against rubrics.
- Test resilience to indirect prompt injection with adversarial tasks.

---

<!-- _header: Scale -->

# Develop agent capabilities

Topics:

- Skills to reuse workflows and domain knowledge.
- MCP servers to connect agents to external tools.
- Retrieval to ground agents in external data.
- Access control to secure tools and data.

Infrastructure:

- Registries to publish and discover skills and servers.
- Vector stores to index and search data for retrieval.

---

<!-- _header: Delegate -->

# Delegate to agents

Factory engineering:

- Build agent pipelines to review changes and investigate incidents.
- Delegate bounded, verifiable tasks for unattended implementation.

Trajectory evaluation:

- Detect drift in agent behavior from trajectory transcripts.
- Probe for policy bypass and autonomous misbehavior through red-teaming.

---

<!-- _header: Delegate -->

# Build agentic systems

Topics:

- Agent definitions to declare instructions and capabilities.
- Agent loops and sessions to run tasks and persist state.
- Subagents and remote agents to delegate and hand off work.
- Permissions and limits to bound agent autonomy and cost.

Infrastructure:

- Sandboxes to isolate agent execution from hosts and networks.
- Observability platforms to monitor and audit agent trajectories.

---

# Takeaways

- **Guide agents.** Learn to build and run LLM applications. Practice steering agents with instruction files and specifications, and detecting drift in prompt outputs.
- **Scale with agents.** Learn to develop and share agent capabilities. Practice equipping agents with a shared harness, and grading workflow outcomes.
- **Delegate to agents.** Learn to build and run agentic systems. Practice delegating work to agent factories, and detecting drift in agent behavior.
