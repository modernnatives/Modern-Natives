# Evidence policy

This policy applies to every claim, citation, dataset, and script in this repository. [METHODOLOGY.md](METHODOLOGY.md) explains how financial records are reconstructed. [EDITORIAL_POLICY.md](EDITORIAL_POLICY.md) explains how findings are written and published.

## 1. What may be published here

This repository supports published work. Material appears here only when a published piece relies on it, and only to the extent that piece relies on it.

The following never belong in this repository, in any branch, issue, pull request, commit message, filename, file metadata, or log:

- names, images, or identifying details of survivors or vulnerable people
- the identity of a confidential source, or anything that could reveal one
- unpublished leads, drafts, private dossiers, and raw archives that have not been reviewed for release
- bank or brokerage account numbers, card numbers, and government identification numbers
- personal contact details, home addresses, and private phone numbers
- passwords, API keys, tokens, and other credentials
- identifiers that a published piece deliberately left out, such as a wallet address the article chose not to print

Public availability alone does not justify republication. A document released by a government agency may still contain details that should not be repeated, including details that were supposed to be redacted.

## 2. Sources

Prefer original records: filings, court records, regulatory orders, bank and transaction records, on-chain receipts, and transcripts. When the original is unavailable, say so and attribute the claim to the source actually read.

Every material claim carries a citation record with:

| Field | Example |
| --- | --- |
| Issuing body | A state financial regulator, a court, a company filing with the SEC |
| Document title and date | Consent order, with the date printed on the order rather than the press-release date |
| Stable location | URL, docket number, SEC accession number, or transaction hash |
| Pinpoint | Page, paragraph, exhibit, figure, line item, or log index |
| What was inspected | Rendered PDF page, OCR text, decoded receipt, explorer index |
| When it was inspected | Date of access, and block number for on-chain state |

A secondary report that summarizes a document is not a citation to that document.

## 3. Classifying claims

Every finding is labeled by what kind of claim it is. The labels are not grades of truth. They describe what the record can support.

| Label | Meaning | What it does not establish |
| --- | --- | --- |
| Documentary observation | What a record shows on its face: an amount, a date, a signature, a transfer | Purpose, intent, or that the record is complete |
| Statement or testimony | What a person or institution said, including denials | That the statement is true |
| Allegation | A claim made by a party, investigator, or complainant | That it has been proved |
| Regulatory finding | A conclusion stated by a regulator in an order or report | A court's judgment, or facts outside the order's scope |
| Settlement | Terms agreed to resolve a matter | Admission of liability, unless the settlement says so |
| Adjudicated finding | A conclusion reached by a court or tribunal after proceedings | Anything beyond what the court decided |
| Reported information | What a news organization or other publication reported | Independent confirmation |
| Inference | A conclusion Modern Natives draws from the evidence, with reasoning shown | Certainty |
| Open question | Something the record does not yet answer | Anything at all |

Some research notes use a shorter four-grade scale. *Documented* covers documentary observations, and adjudicated and regulatory findings within their scope. *Reported* covers reported information. *Alleged* covers allegations and contested statements. *Inferred* covers inferences.

A filing proves that something was filed, not that everything in it is true.

## 4. Knowledge and notice

What an institution could have known is different from what it was told and from what it recorded. Keep these separate:

- **Public availability.** The information existed in public, such as a court docket or a news article.
- **Delivery.** There is evidence it reached the institution or a specific person there.
- **Recorded knowledge.** The institution's own records, or a regulator's account of them, show that it was noticed and acted on.

Public availability is not proof of institutional notice.

## 5. Association

A name in a file is not proof of a crime. Do not infer wrongdoing, common ownership, coordination, or motive from association, proximity, shared counterparties, or appearance in the same records. When a connection is stated, say exactly what links the parties and what the link does not show.

## 6. Verification

- Check consequential figures and quotations against the rendered original, not OCR text alone. Keep a record of the visual check.
- Never invent a figure, citation, quotation, or missing record. If something cannot be found, say so.
- Include material denials, contradictory evidence, and the limits of each source's scope.
- An unexplained difference stays in the record as an exception. It is not rounded away.

## 7. Preservation and integrity

- Keep permitted originals unmodified in approved storage. Many originals will not be redistributed here. In that case the repository holds a citation and a hash, not the file.
- Record the acquisition date and SHA-256 hash of each original.
- Label every file as an original, an extract, or a redacted derivative.
- A matching checksum shows that the bytes have not changed since they were hashed. It does not show that the source is authentic.

## 8. When this policy is unclear

If it is unclear whether something may be published, it is not published until the maintainer decides.
