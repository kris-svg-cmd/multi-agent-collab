# multi-agent-collab

Multi-agent collaboration workspace with coordination protocol.

## Overview

This project uses a multi-agent collaboration protocol to coordinate work across multiple GitHub users, AI agents, models, and development tools.

## Key Concepts

- **GitHub remote repository** is the single source of truth
- **agent-sync branch** stores coordination state (sessions, handoffs, takeovers)
- **Feature branches** for actual code changes
- **ADR** (Architecture Decision Records) for technical decisions

## Getting Started

1. Clone this repository
2. Read `AGENTS.md` for the full collaboration protocol
3. Follow the mandatory workflow before making any changes
4. Use the `agent-sync` branch for coordination state

## Branch Strategy

- `main` — default branch, production code
- `agent-sync` — coordination state only (no product code)
- `work/<github-login>/<agent-slug>/<task-id>-<description>` — feature branches

## Repository Owner

- GitHub: [@kris-svg-cmd](https://github.com/kris-svg-cmd)
