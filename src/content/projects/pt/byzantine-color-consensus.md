---
title: "byzantine-color-consensus"
subtitle: "consenso multiagente tolerante a falhas bizantinas sobre cores"
summary: "Sistema multiagente em que agentes de LLM com visão, cada um como servidor MCP, precisam chegar a um acordo sobre cores — das fáceis às imperceptíveis (ΔE00) — mesmo com agentes falhos ou maliciosos."
stack: ["Python", "MCP", "FastMCP", "Ollama", "asyncio", "colour-science", "Docker"]
status: "in progress"
metrics: []
repoUrl: "https://github.com/lalabohm/byzantine-color-consensus"
date: 2026-11-15
featured: true
---

Projeto final da disciplina **Computação Paralela e Distribuída**, do curso
de Ciência da Computação do IDP.

## Pergunta de pesquisa

> Como a tolerância a falhas bizantinas de um sistema multiagente se degrada
> à medida que a tarefa se aproxima do limite de percepção dos próprios
> agentes?

Cores foram escolhidas porque têm **gabarito objetivo**: o erro pode ser
medido em ΔE00 (CIEDE2000), a métrica padrão de diferença de cor percebida, e
a dificuldade é controlável, de pares muito diferentes (vermelho × verde) até
tons praticamente indistinguíveis (ΔE00 < 1).

## Arquitetura

Cada agente é um **servidor MCP independente** (Model Context Protocol), com
modelo, prompt e estado próprios. O orquestrador é o cliente MCP: chama os
agentes em paralelo, recolhe as saídas e as envia ao servidor de consenso.
Para reduzir erros correlacionados, as réplicas de cada papel usam modelos de
visão diferentes, como Qwen-VL, Gemma e LLaVA.

![Arquitetura do byzantine-color-consensus](https://raw.githubusercontent.com/lalabohm/byzantine-color-consensus/main/docs/diagramas/arquitetura.png)

Os agentes têm papéis distintos — **descritor**, **crítico**, **revisor** e
**juiz** — e nenhum resolve a tarefa sozinho.

## Demonstração

O painel do projeto mostra a votação rodada a rodada, das cores fáceis às difíceis. Clique para assistir.

<figure>
<video controls preload="metadata" playsinline poster="/projects/byzantine-color-consensus/painel-maioria.png" width="900" height="589">
  <source src="/projects/byzantine-color-consensus/painel-maioria.mp4" type="video/mp4">
  Seu navegador não reproduz vídeo.
</video>
<figcaption>Agregação por maioria simples.</figcaption>
</figure>

<figure>
<video controls preload="metadata" playsinline poster="/projects/byzantine-color-consensus/painel-reputacao.png" width="900" height="589">
  <source src="/projects/byzantine-color-consensus/painel-reputacao.mp4" type="video/mp4">
  Seu navegador não reproduz vídeo.
</video>
<figcaption>Agregação ponderada por reputação.</figcaption>
</figure>

## Falhas bizantinas e consenso

O sistema simula agentes que sempre erram, votam ao acaso, são honestos nas
cores fáceis e mentem nas difíceis (*stealth*), tentam convencer os outros
durante o debate (*prompt injection*) ou simplesmente param de responder.

As decisões são tomadas por maioria simples, por voto **ponderado por
reputação**, por agregação robusta no espaço CIELAB (mediana geométrica e
média aparada) ou por debate em rodadas. O projeto compara a versão
centralizada (n ≥ 2f + 1) com a descentralizada (n ≥ 3f + 1).

## Experimentos planejados

- **E1 — Discriminação:** curva psicométrica (acurácia × ΔE00) do consenso,
  comparada com um agente honesto sozinho.
- **E2 — Nomeação:** voto categórico com os 11 termos básicos de cor de
  Berlin & Kay.
- **E3 — Estimativa:** agregação do hex estimado no espaço CIELAB.
- **E4 — Descritor → crítico → revisor:** quanto o ciclo de crítica reduz o
  erro, com e sem críticos bizantinos.
- **E5 — Independência dos modelos:** réplicas do mesmo modelo × modelos
  diferentes.

## Etapa atual

Em andamento. O repositório já traz a arquitetura, os diagramas e um painel
de visualização da votação rodada a rodada; os experimentos ainda estão sendo
implementados.
