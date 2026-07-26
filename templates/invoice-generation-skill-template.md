---
name: {company}-invoices
description: >
  {Company} monthly invoice generation. Use whenever the user asks to generate,
  create, or check invoices for any month, for invoice reconciliation, totals by
  partner, or tax amounts for a period. Triggers: "create invoices for {month}",
  "invoice summary", "{tax} for this month".
---

<!--
TEMPLATE NOTES (delete in your copy)

Document-generation workflows need three things reconciliation doesn't:
immutable numbering, tax rules written as unambiguous math, and a validation
pass BEFORE anything is sent — a wrong invoice is a compliance problem.
-->

# {Company} Invoice Generation

## Company constants

Keep all letterhead facts in ONE config block in the script — legal name
(watch exact spelling), address, tax registration number, place of supply,
contact email. The agent must never retype these from memory.

<!-- Real bug this prevents: our legal name is "…Technologies…" and the agent
     once wrote "…Technology…" from memory. Constants, not recall. -->

## Invoice numbering ★

- Format: `{PREFIX}-{FY}-{sequence}` (e.g. `INV-2526-0042`)
- Sequence is continuous across the fiscal year, never reused, never gapped
- Before generating: read the highest existing number from `{invoice_ledger}`
  — never infer it from memory or from the previous chat

## Tax rules ★

Write these as exact arithmetic, one line per case:

- Intra-state ({home_state} buyer): {tax} split as {X}% + {X}% ({names})
- Inter-state: {2X}% {name}
- Price given is tax-INCLUSIVE → base = price / (1 + rate); tax = price − base
- Rounding: {rule, e.g. round half up to 2 decimals, at line level}

## Product / line-item catalog

| Item code | Description on invoice | HSN/SAC | Rate |
|---|---|---|---|
| {code} | {exact wording} | {code} | {rate} |

## Validation before delivery ★

Every generated batch must pass, in order:
1. Sequence check — numbers continuous with the existing ledger, no duplicates
2. Math check — recompute every line's tax independently; totals must tie
3. Ledger update — append new invoices to `{invoice_ledger}` BEFORE sharing PDFs
4. Cross-check — batch total vs. the source data (orders/bank credits) for the month

## Monthly companion: missing-invoice audit

Pair generation with an audit script that cross-references bank statements and
card statements against the invoice folder, flagging every vendor debit with no
invoice on file — classification: {missing / not required / personal}.

## Known gotchas (append-only)

- {Vendor} invoices arrive named inconsistently — match on amount + date ±3 days
- {Bank} statement exports duplicate reversed transactions — dedup before audit
