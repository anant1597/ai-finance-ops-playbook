# The AI Finance Ops Playbook

**How a non-technical founder built an 8,600-line finance back-office by directing AI agents — and how you can too.**

I'm [Anant Jain](https://github.com/anant1597), cofounder of [Elixir](https://www.elixir.cards/), a health-focused credit card and wellness marketplace in India. I don't write code. But over six months, working with Claude, I built and now operate the automation that runs our entire finance function: transaction reconciliation, rewards accounting, GMV/revenue analytics, P&L, and GST invoicing.

This repo is not that code (it's private — it encodes our partner economics). This repo is the **method**: the architecture, the skill templates, and the lessons, so you can build the same thing for your company.

## Why believe any of this works

Every rupee that moves through Elixir — card transactions, marketplace orders, rewards coins, wallet loads, partner settlements — is reconciled programmatically every month, with exceptions surfaced automatically. The system has caught missing charges, duplicate payment-gateway captures, failed wallet-load webhooks, and settlement mismatches that would each have been silent losses. Our books are audit-grade, and the "team" that does it is me plus AI agents.

## The architecture

Three layers, from bottom to top:

```
┌─────────────────────────────────────────────────┐
│  ORCHESTRATOR  (chief-of-staff skill)           │
│  Routes any request to the right skill;         │
│  holds company context and source-of-truth map  │
├─────────────────────────────────────────────────┤
│  SKILLS  (one SKILL.md per workflow)            │
│  Domain knowledge: data formats, edge cases,    │
│  business rules, gotchas, trigger phrases       │
├─────────────────────────────────────────────────┤
│  ENGINES  (Python scripts)                      │
│  Deterministic pipelines: load → match →        │
│  classify → report (Excel with exception queues)│
└─────────────────────────────────────────────────┘
```

**Engines** are ordinary Python scripts (pandas + openpyxl) that AI wrote under my direction. Each reads raw exports (bank statements, payment-gateway files, partner order dumps), matches records across sources, and writes an Excel workbook with summary sheets and exception queues. Engines are deterministic — the same inputs always produce the same numbers.

**Skills** are the key idea. A skill is a markdown file that teaches the AI everything a new finance hire would need to know about one workflow: which files live where, what every column means, the business rules, the edge cases discovered so far, and the mistakes to never repeat. With a good skill, I operate the whole workflow in natural language: *"new month's data arrived, run the recon"* — and the agent knows exactly what to do.

**The orchestrator** is itself a skill — a routing layer that knows every other skill, when to use it, and where the company's source-of-truth files live. It's the difference between a pile of scripts and a system.

## The five rules that made it trustworthy

Money is involved, so "the AI wrote it and it ran" is not good enough. These rules are what let me sleep:

**1. Deterministic engines, probabilistic operator.** The AI never computes financial numbers ad hoc in chat. It writes and runs *code*, and the code produces the numbers. AI judgment is spent on building, debugging, and interpreting — never on being the calculator.

**2. Engines cross-audit each other.** A separate validation suite recomputes key invariants independently and cross-checks every number that appears in more than one report (does the P&L's revenue match the GMV engine's? does coin cost tie to the rewards ledger?). Any FAIL means a logic break to fix before trusting the month. This has caught real bugs.

**3. Every edge case becomes a permanent rule.** When something weird shows up — a partner changes their transaction ID format, a CSV has malformed rows, an order is a test order — the resolution gets written into the skill file. The system's knowledge compounds; the same question is never debugged twice.

**4. Exceptions, not summaries.** Every report's most important output is the exception queue: the specific transactions that *didn't* reconcile, each with a classification and root cause. A summary saying "98.5% reconciled" is useless without the itemized 1.5%.

**5. Unknown inputs halt the pipeline.** Before any run, the system checks incoming data for values it has never seen (a new transaction description, a new order status). If found, it stops and asks me to classify them rather than guessing. Silent misclassification is how financial automation quietly rots.

## What's in this repo

- [`templates/reconciliation-skill-template.md`](templates/reconciliation-skill-template.md) — the pattern for teaching an agent a reconciliation workflow: data sources, matching rules, checks, exception classes, gotcha log
- [`templates/orchestrator-skill-template.md`](templates/orchestrator-skill-template.md) — the chief-of-staff pattern: skill registry, routing tree, source-of-truth map, registry-maintenance loop
- [`templates/invoice-generation-skill-template.md`](templates/invoice-generation-skill-template.md) — the pattern for document-generation workflows: numbering, tax rules, validation before send
- [`LESSONS.md`](LESSONS.md) — field notes: six specific incidents where the system broke, and the rules that came out of each

## How to start (the path I'd recommend)

Start with your most painful *monthly* workflow — for us it was reconciling card transactions against marketplace orders. Spend a session just explaining the data to the AI and let it build a first engine. Run it on a real month. Every discrepancy it finds is either a bug in the engine or a real problem in your books — both are wins. Write every resolution into a skill file. After two or three monthly cycles the workflow runs on a sentence, and you'll know the pattern well enough to automate the next one.

## Stack

Claude (Cowork / Claude Code) + Agent Skills · Python (pandas, openpyxl) · inputs are ordinary exports (CSV/XLSX) from banks, payment gateways, and partners · outputs are Excel workbooks anyone can open.

---

*If you're a founder doing something similar, I'd like to hear about it: anant@joinelixir.club*
