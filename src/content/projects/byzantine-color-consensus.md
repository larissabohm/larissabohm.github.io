---
title: "byzantine-color-consensus"
subtitle: "Byzantine fault-tolerant multi-agent consensus on colors"
summary: "A multi-agent system in which vision LLM agents, each running as an MCP server, must agree on colors — from easy to imperceptible (ΔE00) — even when some agents are faulty or malicious."
stack: ["Python", "MCP", "FastMCP", "Ollama", "asyncio", "colour-science", "Docker"]
status: "in progress"
metrics: []
repoUrl: "https://github.com/lalabohm/byzantine-color-consensus"
date: 2026-11-15
featured: true
---

Final project for the **Parallel and Distributed Computing** course in IDP's
Computer Science program.

## Research question

> How does a multi-agent system's Byzantine fault tolerance degrade as the
> task approaches the agents' own perceptual limit?

Colors were chosen because they have an **objective ground truth**: error can
be measured in ΔE00 (CIEDE2000), the standard metric for perceived color
difference, and difficulty is controllable, from very different pairs (red ×
green) to practically indistinguishable shades (ΔE00 < 1).

## Architecture

Each agent is an **independent MCP server** (Model Context Protocol), with
its own model, prompt and state. The orchestrator is the MCP client: it calls
the agents in parallel, collects their outputs and sends them to the
consensus server. To reduce correlated errors, the replicas of each role use
different vision models, such as Qwen-VL, Gemma and LLaVA.

![byzantine-color-consensus architecture](https://raw.githubusercontent.com/lalabohm/byzantine-color-consensus/main/docs/diagramas/arquitetura.png)

Agents have distinct roles — **describer**, **critic**, **reviser** and
**judge** — and none of them solves the task alone.

## Demo

The project dashboard shows voting round by round, from easy to hard colors. Click to play.

<figure>
<video controls preload="metadata" playsinline poster="/projects/byzantine-color-consensus/painel-maioria.png" width="900" height="589">
  <source src="/projects/byzantine-color-consensus/painel-maioria.mp4" type="video/mp4">
  Your browser does not support video.
</video>
<figcaption>Simple majority aggregation.</figcaption>
</figure>

<figure>
<video controls preload="metadata" playsinline poster="/projects/byzantine-color-consensus/painel-reputacao.png" width="900" height="589">
  <source src="/projects/byzantine-color-consensus/painel-reputacao.mp4" type="video/mp4">
  Your browser does not support video.
</video>
<figcaption>Reputation-weighted aggregation.</figcaption>
</figure>

## Byzantine faults and consensus

The system simulates agents that always vote wrong, vote at random, stay
honest on easy colors and lie on hard ones (*stealth*), try to persuade the
others during debate (*prompt injection*) or simply stop responding.

Decisions are made by simple majority, **reputation-weighted** voting, robust
aggregation in CIELAB space (geometric median and trimmed mean) or multi-round
debate. The project compares the centralized version (n ≥ 2f + 1) with the
decentralized one (n ≥ 3f + 1).

## Planned experiments

- **E1 — Discrimination:** psychometric curve (accuracy × ΔE00) of the
  consensus, compared with a single honest agent.
- **E2 — Naming:** categorical voting with Berlin & Kay's 11 basic color
  terms.
- **E3 — Estimation:** aggregation of the estimated hex in CIELAB space.
- **E4 — Describer → critic → reviser:** how much the critique loop reduces
  error, with and without Byzantine critics.
- **E5 — Model independence:** replicas of the same model × different models.

## Current stage

In progress. The repository already includes the architecture, diagrams and
a dashboard that visualizes voting round by round; the experiments are still
being implemented.
