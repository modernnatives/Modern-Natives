# Modern Natives research instructions

This is the public companion to Modern Natives, not the working evidence archive. Prepare reviewable changes; the maintainer decides what to release.

## Evidence and attribution

- Prefer original records. For each material claim, record the issuing body, document title and date, a stable URL or public record ID, and the exact page, paragraph, exhibit, filing accession, or transaction/log reference. State what you inspected and when. If the underlying record is unavailable, say so and attribute the claim to the source you actually read.
- Distinguish documentary observations, statements or testimony, allegations, regulatory findings, settlements, adjudicated findings, reported information, inferences, and open questions. A filing proves that something was filed, not that all its assertions are true. Include material denials, contradictory evidence, and scope limits.
- Never invent figures, citations, quotations, or missing records. Check consequential figures and quotations against the rendered original rather than OCR alone. Never infer wrongdoing, common ownership, or motive from association. Public availability is not proof of institutional notice.
- Preserve permitted originals unmodified in approved storage, record acquisition dates and SHA-256 hashes, and distinguish originals from extracts and redacted derivatives. A matching checksum verifies byte integrity, not source authenticity.

## Reproducible financial work

- Keep raw observations, normalized records, and derived results separate. Record amounts, currency and units, dates and time zones, rounding, cutoffs, and matching rules. Use integer minor units or exact decimal arithmetic for money. Provide rerun commands, input versions, and a small releasable test case where possible.
- Deduplicate representations of the same flow. Distinguish verified transaction matches from aggregate agreement or overlapping date windows. Preserve exceptions; never force a reconciliation. State how much data was sampled and what is unknown.
- Distinguish cash movement from purpose, custody, legal title, accounting recognition, and economic entitlement. An announced deal is not a completed settlement; gross credits are not realized income. Do not infer fee settlement or a beneficiary without evidence.

## Public release boundary

- Work only with approved public inputs or synthetic examples. Keep private dossiers, unpublished leads, raw archives pending review, survivor or source identifiers, account numbers, contact details, and credentials out of this repository and out of agent prompts, logs, issues, pull requests, and artifacts. Public availability alone does not justify republication.
- Treat the entire public repository, including branches and draft pull requests, as public. Use local work for drafts; do not push, open a public PR, merge, publish, or enable publishing automations without maintainer approval for the exact content and destination. Do not contact sources, buy records, or submit requests without approval.
- Before proposing release, review the complete diff, including metadata, hidden columns, OCR layers, filenames, sample data, and logs. Check citations and calculations from clean inputs. Summarize what changed, what was verified, and what remains unresolved. If a release boundary is unclear, stop and ask the maintainer.
- Document material corrections with the date, source, reason, and effect on the conclusion. Never carry earlier sensitive content forward to explain a correction.

## Repository policies

The standards above are set out in full in `EVIDENCE_POLICY.md`, `METHODOLOGY.md`, `EDITORIAL_POLICY.md`, `CORRECTIONS.md`, and `SECURITY.md`. Operating rules for agents, including the handoff note expected at the end of every task, are in `AGENTS.md`.
