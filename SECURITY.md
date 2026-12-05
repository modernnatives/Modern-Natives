# Security and data exposure

## What to report

Please report:

- personal data, account numbers, identification numbers, or contact details that appear anywhere in this repository, including commit history, file metadata, and hidden spreadsheet columns
- anything that could identify a survivor or a confidential source
- passwords, API keys, or other credentials
- a problem in a script or dataset that could expose data or run unintended code

## How to report

If this repository's Security tab shows a **Report a vulnerability** button, you can use it. Reports made there are private.

Otherwise, email **modernnatives@proton.me** with the file path or commit and a short description. Do not attach the sensitive material itself.

## What not to send through GitHub

Issues, pull requests, discussions, and comments on this repository are public, and so is every branch, including draft pull requests. Do not use them to send:

- documents, tips, or leads
- information about survivors or other vulnerable people
- your own identity, if you need it protected

Neither GitHub nor ordinary email is an anonymous channel. Modern Natives cannot promise confidentiality for anything sent through them.

## How exposures are handled

When sensitive material is found in this repository, Modern Natives will:

1. remove it from the current files
2. remove it from the repository history where possible, and ask GitHub to clear cached views if needed
3. revoke and replace any exposed credential
4. record the removal in [CORRECTIONS.md](CORRECTIONS.md) without repeating the material

Copies made before removal, including forks and clones, may persist beyond the publication's control.

## Safeguards

**Repository settings verified as enabled** (December 5, 2026):

- **Pull requests required for the main branch.** An active ruleset, "Require pull requests on main", requires every change to reach the main branch through a pull request. Confirmed by the maintainer and on the repository's public Rules page.
- **Secret scanning.** Confirmed by the maintainer in the repository's settings.

**Proposed repository settings, not yet verified:**

- push protection for secret scanning
- private vulnerability reporting

**Working practices:**

- Private research is kept outside this repository.
- Before anything is released, the maintainer reviews the complete diff and every commit that would be pushed, including metadata, hidden columns, OCR layers, filenames, sample data, and logs.
- The `.gitignore` file excludes private working folders, archives, and common credential files. It is a backstop, not a privacy check.
