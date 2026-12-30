# EPA — Electrical Project Auditor

**Find electrical document contradictions before handover.**

EPA reads a project's electrical documents together — equipment schedules, load
lists, cable schedules, datasheets and drawings — and deterministically compares
the same equipment across every source. Every finding carries its evidence:
document, exact location, and both conflicting values.

## Live demo

Synthetic Harbor North sample project (5 documents, 6 linked equipment groups,
16 comparisons, 3 conflicts):

**https://idrees619.github.io/epa-electrical-project-auditor/**

> This repository contains the public synthetic demo only — not the EPA source
> code. The demo accepts no uploads. Do not submit real project documents.

## What the demo shows

| Equipment | Property | Conflict |
|---|---|---|
| CB-13 | Breaking capacity (Icu) | 25 kA vs 36 kA |
| M-102 | Motor rating | 30 kW vs 37 kW |
| T-20 | Transformer secondary voltage | 400 V vs 415 V |
| T-02 | Transformer rating | 1 MVA = 1000 kVA — correctly no finding |

## Why deterministic?

- **Every cell checked** — all linked values across all documents are compared;
  nothing is sampled or summarised.
- **Same input, same result** — re-running reproduces identical findings.
- **Evidence, not opinion** — each conflict cites document and location.
- **Explicit coverage** — comparisons executed and exclusions are reported, so
  silence is never mistaken for a pass.
- **Unit-aware** — equivalent values in different units raise no false alarm.

## Scope and limits

EPA reports document contradictions. It does not certify design safety or code
compliance, and it does not decide which value is correct. Validation so far is
on synthetic projects; field accuracy requires testing on real, anonymised
project documents with engineer review.

## Contact

Built by Edris Shamsulhaq — electrical engineer. Interested in a pilot audit on
an anonymised project, licensing, or acquisition? Open an issue on this
repository.
