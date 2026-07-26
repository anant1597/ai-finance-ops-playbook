# Lessons from six months of AI-operated finance ops

Honest notes — including what broke.

## What worked better than expected

**The skill file is the product, not the code.** The Python is replaceable; an AI can regenerate an engine in an afternoon. What can't be regenerated is the accumulated domain knowledge — every edge case, every partner quirk, every "this order is a test order, confirmed by the CFO on this date." Writing those into skill files as they're discovered is the single highest-leverage habit. Our main reconciliation skill is ~900 lines and almost all of it is earned knowledge.

**Being non-technical is less of a handicap than expected — but only because verification doesn't require reading code.** I verify outcomes, not implementations: do the engines' numbers tie to each other, to bank statements, and to partner settlements? That's finance work, not engineering work, and it's exactly what a founder should be good at.

**Excel as the output format.** Tempting to build dashboards; wrong. Excel workbooks with exception queues are what accountants, auditors, and partner ops teams actually consume. Meet the ecosystem where it is.

**Natural-language operations compound.** The first recon took days of back-and-forth. The tenth month's run was one sentence. The cost structure of this approach is heavily front-loaded, which is exactly what you want.

## What broke (and the fixes that became rules)

**Silent version drift.** At one point three near-copies of the same script existed (`_new`, `.bak`, and current) — and the `_new` one was actually the *older* one. An AI session picked the wrong file once. Fix: ruthless naming discipline, backups get dated suffixes, and the skill file names the one canonical script.

**The orchestrator rotted quietly.** New skills were created over two months without updating the routing registry, so the "chief of staff" didn't know they existed. Fix: skill-creation checklist ends with "update the registry" — the meta-skill maintains itself or it dies.

**Fuzzy matching false-positives.** Early matching logic let a cancelled order claim a payment token that belonged to an active order with the same user and amount. Caught by a cross-check, not by eyeballing. Fix: fuzzy tokens are consumed once, active orders claim first, and matching pools are period-filtered. General rule: every fuzzy rule needs a written constraint that bounds its false-positive behavior.

**Malformed input files.** Payment-gateway CSVs occasionally contain broken rows; skipping them silently made a month look 4% under-reconciled. Fix: row-count sanity checks after every load, and the gotcha written into the skill.

**AI recall of company facts.** An agent once typed our legal entity name slightly wrong ("Technology" vs "Technologies") on a document. Fix: all letterhead facts live in config blocks; agents never write them from memory.

## Honest limits

- **This is leverage, not magic.** I spent real hours: explaining data, checking numbers against statements, classifying edge cases. The AI removed the coding barrier, not the thinking.
- **You must be the domain expert.** The AI catches logic errors; it cannot catch a business rule you never told it. Every wrong number we've ever shipped traced back to a rule that lived in my head.
- **Determinism is non-negotiable for money.** Anything where the AI "just answers" with a financial figure, rather than running code that produces it, eventually disappoints. We learned to make even one-off analyses run through scripts.
- **Auditors will ask "who wrote this?"** Have an answer: the code is deterministic, version-controlled, and its outputs tie to bank statements. Provenance of authorship matters less than verifiability of output — but be ready for the conversation.

## If I started again today

1. Start with reconciliation, not reporting — recon has ground truth (the bank), so you find out immediately whether the system works
2. Create the validation suite in month one, not month four
3. Put everything in git from day one (we did this embarrassingly late)
4. Write the orchestrator skill as soon as you have three skills
5. Never let a debugging session end without appending what was learned to a skill file
