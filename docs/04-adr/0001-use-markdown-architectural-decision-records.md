---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The repository makes several technical choices: the database, the query generator, the transaction design, the migration tool and the module layout. The reasons for these choices appear only in scattered notes, such as `2) Backend/Go_Transaction/Learn.md` and the learning notes in the exercise folders. Without a record, the reasons are hard to recover. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* The reasons for each technical choice must be findable by a new reader.
* Records must live in the repository, in plain text, next to the code.
* A record must show the options that were considered, not only the result.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed in the same commit (or pull request) as the code change, and has a known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that alters the architecture comes with a new ADR, and the [ADR index](README.md) lists every record. The ADR files in `docs/04-adr/` follow the MADR 4.0 headings checked by the documentation checker.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. That record chose Markdown files in `docs/adr/`, in Nygard format. The decision to keep Markdown records, one per decision, is unchanged. The format is now MADR 4.0.

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: commit `536e6bc` (the commit that added the records), `docs/04-adr/template.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

MADR: https://adr.github.io/madr/
