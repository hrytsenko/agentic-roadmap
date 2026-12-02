---
title: LLM applications
description: Build and run LLM-powered applications.
sidebar:
  order: 1
---

Build and run LLM-powered applications.

## Topics

Integrate applications with models.

- System instructions and conversations to steer model behavior across turns.
- Structured outputs to enable machine-to-machine integrations.
- Tool calling to trigger external actions and fetch live data.
- Guardrails and error handling to manage untrusted content and failed responses.

## Infrastructure

Run applications in production.

- Gateways to control access, budgets, and fallbacks across providers.
- Inference servers to run self-hosted models.

## Exercises

- Build an LLM application that uses structured outputs and custom tools.
- Route an LLM application through a gateway to a self-hosted model.

## Resources

Platform APIs:

- [Anthropic Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages)
- [OpenAI Responses API](https://developers.openai.com/api/docs/quickstart)
- [Google Interactions API](https://aistudio.google.com/docs/interactions-overview)

Infrastructure tools:

- [LiteLLM](https://www.litellm.ai/)
- [Ollama](https://ollama.com/)

Open standards:

- [Open Responses](https://openresponses.org/)

Security frameworks:

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)
