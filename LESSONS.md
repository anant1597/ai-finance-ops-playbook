# Field notes: what actually broke

Every rule in the templates exists because something went wrong. These are the incidents.

## The wrong script version got picked

At one point three near-copies of the reconciliation engine existed: `engine.py`, `engine_new.py`, and a dated `.bak`. Despite the name, `engine_new.py` was the *older* one. An AI session picked it and ran a month's recon on stale logic. Nothing in the output looked wrong — the numbers were just quietly out of date.

**Rule that came out of it:** one canonical filename per engine, named in the skill file; backups always get dated suffixes (`engine.py.bak_20260704`), never adjectives.

## A cancelled order stole an active order's payment

Our fuzzy matcher paired unidentified card debits to orders by user + amount. A cancelled order and an active order from the same user for the same amount existed in the same month — and the cancelled one claimed the payment token first, making the active order look unpaid. Caught by a cross-check between engines, not by anyone eyeballing the report.

**Rules that came out of it:** fuzzy tokens are consumed exactly once; active orders claim before cancelled ones; matching pools are filtered to the analysis month; every fuzzy rule must have a written constraint bounding its false-positive behavior.

## A month looked 4% under-reconciled because of broken CSV rows

Payment-gateway exports occasionally contain malformed lines. The parser skipped them silently (`on_bad_lines="skip"`), so hundreds of real transactions never entered the recon and showed up as apparent gaps.

**Rule:** after every file load, compare row count against expectation; large shortfall = check for bad lines before investigating "missing" transactions.

## The AI typed our legal name wrong on a document

Our entity is "…Technologies Private Limited." An agent writing an invoice from memory produced "…Technology Private Limited." One letter, on a tax document.

**Rule:** every letterhead fact — legal name, tax registration, address — lives in a config block the script reads. Agents never write company facts from recall. The skill file itself notes the exact spelling.

## The orchestrator quietly went stale

New skills were built over two months without updating the chief-of-staff's routing registry. The orchestrator confidently routed around skills it didn't know existed — no error, just silently worse behavior.

**Rule:** skill creation isn't done until the registry entry is written and the orchestrator is re-saved. A system that maintains its own index, or it rots.

## Gateway exports have a 90-day cap — and it produced phantom gaps

Transactions newer than a file's export timestamp appeared as one-sided reconciliation gaps every single month, and early on we investigated them as real issues each time.

**Rule:** the skill file now documents this pattern ("re-export closes them, no financial action needed") so it's classified in seconds instead of re-debugged. Generalization: any recurring false alarm gets written down once with its resolution.

## If I started again

1. Start with reconciliation, not reporting — recon has ground truth (the bank), so you find out immediately whether the system works
2. Build the validation suite in month one, not month four
3. Put everything in git from day one (we did this embarrassingly late)
4. Write the orchestrator skill as soon as you have three skills
5. Never let a debugging session end without appending what was learned to a skill file
