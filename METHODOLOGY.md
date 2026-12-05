# Methodology

How Modern Natives reconstructs financial activity and packages the work so others can check it. Evidence standards are in [EVIDENCE_POLICY.md](EVIDENCE_POLICY.md).

## 1. Release packages

Each published finding that rests on data gets a package. Packages live under:

```
investigations/<series>/<piece>/
```

For example, `investigations/economy-of-impunity/part-1/` or `investigations/economy-of-favors/evidence-update-2026-12-05/`.

A package contains:

| Item | Purpose |
| --- | --- |
| `START_HERE.md` | Which published piece the package supports, the question it answers, the cutoff date or block, what was and was not checked, and how to rerun it |
| `SOURCES.md` | One citation record per source, in the format set out in the evidence policy |
| `data/raw/` | Observations as retrieved, or a pointer and hash where the original cannot be redistributed |
| `data/normalized/` | Cleaned records with stable row IDs, one row per observation |
| `derived/` | Outputs produced by the scripts, never edited by hand |
| `scripts/` | The code that turns normalized records into derived results |
| `REVIEW.md` | The record of who checked which claims, how, and with what result, ending with the maintainer's approval |
| `SHA256SUMS` | Hashes of every file in the package |

Small packages may be flat, provided `START_HERE.md` explains the layout. Numbered files (`01_…csv`, `02_…csv`) are fine when the order matters.

## 2. Keep three layers apart

1. **Raw observations.** Exactly what a record shows. Never corrected in place. If a value is wrong in the source, the raw file keeps the wrong value and the normalized layer notes the problem.
2. **Normalized records.** One consistent schema: amount, currency or token, units, date and time zone, sender, receiver, source citation, and a note field.
3. **Derived results.** Totals, matches, and reconciliations produced by code from the normalized layer.

Any number that appears in a published piece should be traceable through these layers to a cited record.

## 3. Money, units, and time

- Use integer minor units or exact decimal arithmetic. Never use binary floating point for money.
- Record the currency or token, and for tokens the contract address and decimals.
- Record dates with time zones. For on-chain data, record the block number and use UTC.
- State any rounding, and round only for display.
- State the cutoff: the last date, block, or document the analysis covers.

## 4. Matching and reconciliation

Every comparison between two sets of records gets one of these statuses:

| Status | Meaning |
| --- | --- |
| Verified match | The same transaction is identified on both sides by amount, date, parties, and a reference that ties them together |
| Candidate match | The records are consistent but not tied together, or they differ slightly in a way that has not been explained |
| Aggregate agreement | Totals agree for a period. This does not show that the two sets contain the same transactions |
| Overlapping window | Two reports cover overlapping periods. Their contents may or may not overlap |
| Exception | An item on one side has no counterpart on the other |

Rules:

- Never force a reconciliation. Exceptions stay in the output.
- Report the matching rule, how much of the data was sampled, and what is unknown.
- Count checks matter. If one source lists N transactions and the reconstruction already has N without covering every period, they cannot all be one-to-one matches.
- A percentage reconciled by amount is not a match rate.

## 5. Duplicates and gross figures

- Deduplicate different representations of the same flow: a bank statement, a court exhibit, a report appendix, and a second release of the same page are not four transfers.
- Sums across overlapping reports are gross figures. Label them as such and do not present them as unique transfers or as money established to be illicit.
- Do not add figures from sources whose underlying membership is unknown.

## 6. What a transfer does and does not show

A transfer shows that value moved. It does not by itself show:

- why it moved, or what it paid for
- who owned the money beneficially
- who held legal title or custody
- how either party accounted for it
- whether it settled an obligation, such as a fee

An announced deal is not a completed settlement. Gross credits are not realized income. Do not infer that a fee was paid, or who benefited, without a record that says so.

## 7. On-chain records

- Use transaction receipts and decoded event logs from the authentic contract address. Confirm the address against the issuer's own documentation.
- Read historical state (balances, owners, thresholds, roles) at a stated block.
- Treat block-explorer indexes as cross-checks, not as the primary record.
- In a fungible pool, report a balance-constrained range (the minimum and maximum a source could have contributed), not a single token lineage.
- An address that signed or submitted a transaction is not a natural person. Say which addresses could act, not who held the keys, unless a record identifies them.
- A finding counts as reproduced only when it has been rerun against an independent node or data provider and the results match.

## 8. Reproducibility

Each package states:

- the command that reruns it, such as `python scripts/reconcile.py`
- the Python version and any dependencies
- the versions or hashes of its inputs
- a small synthetic test case, where the real inputs cannot be released

Before a package is proposed for release, rerun it from clean inputs and confirm that it produces the published figures.

## 9. Levels of assurance

How independent a check is depends on what went into it, not on how many reviewers agree. Each level below establishes something different. Never describe one as another.

| Check | What it establishes |
| --- | --- |
| Two reviewers read the same summary | Agreement only |
| Independent code processes the same archived data | Computational reproducibility |
| The data is retrieved again, independently, from the original source | Source verification |
| Independent primary records corroborate the finding | Evidentiary corroboration |
| Competing explanations are deliberately tested | Analytical robustness |

## 10. Review record

Each package's `REVIEW.md` holds one row per check:

| Date | Reviewer | Claim or figure | Result | Level of assurance | What was checked | Notes |
| --- | --- | --- | --- | --- | --- | --- |

The result is one of:

- **Confirmed.** The reviewer independently reached the same result from the cited records.
- **Challenged.** The reviewer disagrees or could not reproduce the result. The reason is stated.
- **Corrected.** The claim or figure was changed after a challenge. The row links to the change.
- **Not checked.** The claim was outside the review, or the records were unavailable.

A challenge stays in the record until it is resolved. The final row records the maintainer's decision to approve or hold the release.

## 11. Limits

Every `START_HERE.md` ends with a section on limits: what the package cannot show, what was not retrieved, and which questions remain open.
