---
title: Evaluation
description: Use evaluations to ensure quality, from prompt outputs to agent trajectories.
sidebar:
  order: 2
---

Use evaluations to ensure quality, from prompt outputs to agent trajectories.

## Prompt evaluation

Evaluate the outputs of prompts and conversations. Define what good output looks like and build representative evaluation datasets. Check whether responses meet expectations by using code-based graders for deterministic checks and model-based graders for semantic checks. Re-run evaluations as prompts and models change, since quality can degrade without visible failures, and use the results to compare models. Confirm that prompts hold up when untrusted content tries to override their instructions.

Capabilities:

- Detect drift in output quality with regression suites.
- Test resilience to prompt injection with adversarial inputs.

## Workflow evaluation

Evaluate the outcomes of reusable workflows on realistic tasks. Multi-step tasks rarely have a single correct output, so define rubrics, grade outcomes against them, and treat the results as release gates. Confirm that workflows stay on course when the tools and files they read contain malicious instructions.

Capabilities:

- Grade multi-step workflow outcomes against rubrics.
- Test resilience to indirect prompt injection with adversarial tasks.

## Trajectory evaluation

Evaluate the behavior of autonomous agents on real tasks. Agents can reach the same goal through acceptable or unacceptable paths, so examine what they attempt, which tools they use, how they handle failures, and whether they respect constraints. Track this behavior over time, as it can regress while outcomes still look good. Confirm that agents stay within their limits under deliberate pressure, since greater autonomy raises the cost of misbehavior.

Capabilities:

- Detect drift in agent behavior from trajectory transcripts.
- Probe for policy bypass and autonomous misbehavior through red-teaming.

## Resources

Evaluation frameworks:

- [Promptfoo](https://www.promptfoo.dev/)
- [Inspect](https://inspect.aisi.org.uk/)

Security frameworks:

- [MITRE ATLAS](https://atlas.mitre.org/)
- [OWASP GenAI Red Teaming Guide](https://genai.owasp.org/resource/genai-red-teaming-guide/)
