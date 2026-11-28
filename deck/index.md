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

- **Guide agents.** Build with agents interactively, guiding each step and checking each output.
- **Scale with agents.** Extend what agents can do, share it with the team, and give agents feedback on their own output.
- **Delegate to agents.** Run agents unattended, monitor and score their work rather than guide it, and coordinate agents on larger tasks.

---

<!-- _header: Guide -->

# Guide agents

Use agents for **personal productivity**:

- Use agents to implement changes.
- Use instruction files to guide agents with project conventions.
- Use human-in-the-loop control to review and steer agent changes.

Use infrastructure to **run LLM applications in production**:

- **Gateways** to control access, budgets, and fallbacks across providers.
- **Self-hosted models** to meet data sovereignty and cost constraints.
- **Vector stores** to index and search data for retrieval.

---

<!-- _header: Guide -->

# Build LLM applications

Topics:

- **Context engineering.** Assemble context for model invocation. Learn system instructions, prompt templates, retrieval, and guardrails.
- **LLM platforms.** Integrate applications with models. Learn conversation state, structured outputs, tool calling, and error handling.
- **Evaluation.** Evaluate prompt outputs. Learn evaluation datasets, code-based and model-based graders, and prompt injection testing.

Exercises:

- Build an LLM application that uses retrieval and custom tools.
- Route an LLM application through a gateway to a self-hosted model.

---

<!-- _header: Scale -->

# Scale with agents

Use agents for **team productivity**:

- Use specification-driven development to steer agents with shared intent.
- Share commands, skills, and hooks across the team to streamline workflows.
- Apply verification gates and regression checks to validate agent changes.
- Integrate agents into pipelines to review changes before human review.

Use infrastructure to **share and govern capabilities across the organization**:

- **Marketplaces** to distribute skills and servers as plugins.
- **Gateways** to centralize access, policy, and audit for MCP servers.
- **Scanners** to vet skills and servers against supply-chain risks.

---

<!-- _header: Scale -->

# Develop agent capabilities

Topics:

- **Agent skills.** Develop and package reusable workflows. Learn descriptions, instructions, progressive disclosure, and scripts.
- **MCP servers.** Expose and secure tools and data. Learn tools and resources, tool descriptions and schemas, local and remote servers, and authorization.
- **Evaluation.** Evaluate workflow outcomes. Learn regression suites, external rubrics, and indirect prompt injection testing.

Exercises:

- Build an agent skill and distribute it as a plugin.
- Build an MCP server and connect it to an agent through a gateway.

---

<!-- _header: Delegate -->

# Delegate to agents

Use agents for **task delegation**:

- Delegate bounded, verifiable tasks to autonomous agents.
- Extend agents with specialized skills and external tools.
- Control agent autonomy and blast radius.
- Use scorers to triage changes for human review.

Use infrastructure to **run and monitor agents in production**:

- **Sandboxes** to isolate agent execution from hosts and networks.
- **Durable execution** to resume long-running agents after failures.
- **Tracing** to record agent trajectories for monitoring and audit.

---

<!-- _header: Delegate -->

# Build agentic systems

Topics:

- **Agents.** Build and control autonomous agents. Learn the agent loop and stop conditions, built-in tools and custom capabilities, compaction and memory, and hooks and human approvals.
- **Orchestration.** Compose and coordinate agents on complex tasks. Learn subagents and handoffs, remote agents, shared state, and budgets and limits.
- **Evaluation.** Evaluate agent behaviors. Learn drift detection from trajectory transcripts, internal rubrics for self-critique, and red-teaming.

Exercises:

- Build an agent with custom capabilities and run it in a sandbox.
- Coordinate two agents on a task and trace their trajectories.
