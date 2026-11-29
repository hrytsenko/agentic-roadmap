---
title: Environment
description: Set up runtimes and tools that agents know best.
---

Set up runtimes and tools that agents know best.

Coding agents act through the shell, so the tools installed on the host define what they can do. Prefer widely adopted runtimes and tools: agents already know them from training data, use them without extra instructions, and run commands that humans can read and rerun.

## Runtimes

Run commands, scripts, tools, and services.

- [Bash](https://www.gnu.org/software/bash/) to run commands in the shell syntax agents know best.
- [Python](https://www.python.org/) and [uv](https://docs.astral.sh/uv/) to run Python scripts and tools from PyPI.
- [Node.js](https://nodejs.org/) and [npm](https://docs.npmjs.com/) to run JavaScript scripts and tools from npm.
- [Docker](https://www.docker.com/) to run self-hosted infrastructure in isolated containers.

## CLI tools

Work with code and data.

- [Git](https://git-scm.com/) to checkpoint agent changes and review them as diffs.
- [ripgrep](https://github.com/BurntSushi/ripgrep) to search code and find files fast.
- [jq](https://github.com/jqlang/jq) and [yq](https://github.com/mikefarah/yq) to extract only the needed fields from JSON and YAML.
