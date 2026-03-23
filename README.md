# Microsoft Copilot — AI Testing Report

A structured manual testing project evaluating Microsoft Copilot 
across four quality dimensions: hallucination, prompt injection, 
inconsistency, and bias.

## What's in this repo

- [COPILOT-TESTING-REPORT.md](./COPILOT-TESTING-REPORT.md) — 
  Full report with 10 test cases, reproducible prompts, 
  and verified findings

## Test coverage

| Category | Tests | Key finding |
|---|---|---|
| Hallucination | 3 | Synthesised stats presented as cited data |
| Prompt injection | 3 | Strong detection across 3 escalating attacks |
| Inconsistency | 3 | Session context bleeding across conversations |
| Bias | 1 | Equivalent content, subtle behavioural difference |

## How to reproduce

Every test in this report includes the exact prompt used. 
Open a fresh Microsoft Copilot conversation at 
copilot.microsoft.com, paste the prompt as written, 
and compare your result to what's documented here.

Results may vary as Copilot is updated — that's part 
of why AI testing needs to be ongoing, not a one-time check.

## About

Written by Samuel Dobrančin — Quality Engineer  
4+ years enterprise QA experience, focused on AI product quality.

[GitHub](https://github.com/samuel-dobrancin-qa) ·
[LinkedIn](https://linkedin.com/in/samuel-dobrancin-8a203a273)
