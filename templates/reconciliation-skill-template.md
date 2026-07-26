---
name: {workflow}-reconciliation
description: >
  {Company} {workflow} reconciliation engine — use this skill whenever the user
  wants to run, update, extend, debug, or interpret the {workflow} reconciliation.
  Triggers include: "run the recon", "new month data arrived", "why is this
  transaction flagged", "{SourceA} doesn't match {SourceB}", or any mention of
  {engine_script}.py or {Report_Name}.xlsx.
---

<!--
TEMPLATE NOTES (delete in your copy)

This is the pattern we use at Elixir for every reconciliation workflow.
The skill file is the agent's institutional memory: everything a new finance
hire would need to know, written down once, appended to forever.

Sections marked ★ are the ones that make or break the skill in practice.
-->

# {Workflow} Reconciliation

## What this produces

`{Report_Name}.xlsx` with these sheets:
- **Summary** — month-wise totals: reconciled / exceptions / resolved
- **{Month} sheets** — transaction-level detail per month
- **Exception Detail** — every unreconciled item with classification and root cause

## Data sources ★

| File pattern | Folder | Loading rule |
|---|---|---|
| `{source_a_export}_*.csv` | `{folder_a}/` | Auto-pick most recently modified match |
| `{source_b_export}_*.xlsx` | `{folder_b}/` | Load ALL files, dedup by `{unique_id}` |

<!-- Write down WHY each loading rule exists. Example from our system:
     payment-gateway exports are capped at 90 days, so overlapping windows
     accumulate — load all files and dedup by transaction ID. -->

## Matching rules ★

Describe exactly how a record in Source A is matched to Source B, in priority order:

1. **Exact ID match** — `{field_a}` == `{field_b}`
2. **Derived ID match** — e.g. ID embedded in a reference string; give the regex and an example
3. **Fuzzy fallback** — e.g. same user + same amount within ±2h; state the constraints
   that prevent false positives (time window, one-consumption-per-token, period filter)

<!-- ★ Fuzzy matching WILL create false positives unless you write down its
     limits. Ours: a fuzzy token may be claimed once, active orders claim
     before cancelled ones, and only within the analysis month. -->

## The checks

One line per check, lettered, stating what it catches and its severity:

- **Check A — {name}**: {what it catches}. Severity: {exposure / info}.
- **Check B — {name}**: ...

## Exception classes

Every unreconciled item gets exactly one classification. List them with the
action each one requires (e.g. "🔴 Missing charge — raise with {partner} ops",
"🟡 Timing — resolves next export, no action").

## Known gotchas ★ (append-only — never delete entries)

<!-- This section is the compounding asset. Every debugging session ends by
     adding a line here. Real examples of the *kind* of thing that belongs: -->

- `{Source}` CSVs contain malformed rows; parsed with `on_bad_lines="skip"` —
  if a file yields far fewer rows than expected, check this first.
- The `MONTHS` dict already contains the year — do NOT append it again when
  formatting labels (produces "Mar-26-26").
- Transactions after a file's export timestamp appear as one-sided gaps —
  re-export closes them; no financial action needed.
- Order `{id}` is a confirmed test order (per {who}, {date}) — excluded via
  `DUMMY_ORDER_IDS`.

## Mandatory pre-run check ★

Before every run, scan incoming files for `{field}` values not in
`KNOWN_{FIELD}S`. If any are found, STOP and ask the user to classify each one.
Never guess a classification.

## Monthly run procedure

1. User drops new exports into the folders above (no renaming needed)
2. Run the pre-run check
3. `python3 {engine_script}.py`
4. Open the report; walk the user through the Summary and every new exception
5. Any new edge case resolved → append it to Known Gotchas above
