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
- **Delegate to agents.** Run agents unattended in engineering pipelines, monitor and verify their work rather than guide it, and coordinate agents on larger tasks.

---

<!-- _header: Guide -->

# Guide agents

Context engineering:

- Use instruction files to guide agents with project conventions.
- Use specification-driven development to steer agents with explicit intent.

Prompt evaluation:

- Capture golden examples in evaluation datasets.
- Check responses with code-based and model-based graders.
- Test resilience to prompt injection with adversarial inputs.

---

<!-- _header: Guide -->

# Build LLM applications

Topics:

- **System instructions and conversations** to steer model behavior across turns.
- **Structured outputs** to enable machine-to-machine integrations.
- **Tool calling** to trigger external actions and fetch live data.
- **Guardrails and error handling** to manage untrusted content and failed responses.

Infrastructure:

- **Gateways** to control access, budgets, and fallbacks across providers.
- **Inference servers** to run self-hosted models.

---

<!-- _header: Scale -->

# Scale with agents

Harness engineering:

- Share commands, skills, and hooks across the team to streamline workflows.
- Apply verification gates and regression checks to validate agent changes.

Workflow evaluation:

- Detect drift in outcome quality with regression suites.
- Grade multi-step workflow outcomes against external rubrics.
- Test resilience to indirect prompt injection with adversarial tasks.

---

<!-- _header: Scale -->

# Develop agent capabilities

Topics:

- **Agent skills** to package procedures and domain knowledge.
- **MCP servers** to expose tools and resources from external systems.
- **Retrieval** to ground agents in relevant external data.
- **Identity and access control** to secure tools and data.

Infrastructure:

- **Registries** to publish and discover skills and servers.
- **Vector stores** to index and search data for retrieval.

---

<!-- _header: Delegate -->

# Delegate to agents

Factory engineering:

- Build agent pipelines to review changes and investigate incidents.
- Delegate bounded, verifiable tasks for autonomous implementation.

Trajectory evaluation:

- Detect drift in agent behavior from trajectory transcripts.
- Guide self-critique and verify task completion with internal rubrics.
- Probe for misuse, policy bypass, and autonomous misbehavior through red-teaming.

---

<!-- _header: Delegate -->

# Build agentic systems

Topics:

- **Agent definitions** to declare instructions and capabilities.
- **Execution and sessions** to run tasks and persist agent state.
- **Subagents and remote agents** to delegate and hand off work.
- **Permissions and limits** to bound agent autonomy and cost.

Infrastructure:

- **Sandboxes** to isolate agent execution from hosts and networks.
- **Observability platforms** to record agent trajectories for monitoring and audit.
