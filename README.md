# Collinear AI Concept — SimLabs Multi-Turn Eval & Failure Triage

> **Unofficial concept by Khushboo Malik for Collinear AI.**
> I was reading about Collinear AI's SimLabs environments and multi-turn agent evals. When I built an LLM eval harness for my own agentic project, the hardest part wasn't the aggregate score, it was spotting the exact tool call where a new prompt regressed. So I built a quick prototype of a trajectory diff and failure-mode triage view on sample runs. Would love to hear what you think!

## What it shows
- **Run-over-run trajectory diff:** Compares baseline vs candidate agent traces step by step and highlights the exact diverging tool call.
- **Failure-mode bucketing:** Filters diffs by Regressions, Fixes, and Guardrail edge cases with actionable fix hints.
- **Interactive ship gate:** Marking regressions triaged dynamically flips the release gate from HOLD to READY TO PROMOTE.

## Tech
Self-contained static HTML/CSS/JS with mock SimLabs trace data, hosted on GitHub Pages.
