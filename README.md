
# Agentic AI Workflow Design (n8n + Gemini API)

Hands-on project work exploring how to design and build multi-agent AI systems — architecting systems where multiple AI agents coordinate to complete real business tasks, rather than relying on a single prompt-response chatbot.

Built in [n8n](https://n8n.io) using the Google Gemini API, with two core agent orchestration patterns implemented end to end.

## Workflows

| Workflow | Pattern | Best for |
|---|---|---|
| [JD-Driven Candidate Evaluator](./workflows/jd-candidate-evaluator.md) | Serial | Multi-step processes where order matters and each step depends on the last |
| [Product Review Analyzer](./workflows/product-review-analyzer.md) | Parallel | Independent analyses that don't need each other's results — run faster in parallel |

## Core Skills Demonstrated

**Agent Orchestration Patterns**
- **Serial pattern** — chaining agents where each step's output is required input for the next, with decision logic (score thresholds, pass/fail branching) that triggers different downstream actions.
- **Parallel pattern** — fanning out a single input to multiple independent agents running concurrently, then merging their outputs into one structured result.

**Applied AI System Configuration**
- Tuning LLM temperature per task — low/zero for consistent, rule-based evaluation; higher for creative generation — and understanding why that distinction matters for reliability.
- Connecting AI agents to real business tools and data (Google Sheets, Gmail) to move outputs from generated text to automated action.
- Designing structured, auditable evaluation criteria (weighted scoring) so an agent's judgment isn't a black box.
- Building and testing branching decision logic based on agent output.

## Why This Matters

This project reflects a practical mental model for a question every PM now has to answer when scoping AI features: *should this be one agent or several, and if several, how should they be organized?* It's the difference between evaluating AI build proposals at a surface level and being able to reason about agent architecture trade-offs directly with engineering.

## Tools Used
n8n · Google Gemini API · Google Sheets · Gmail
