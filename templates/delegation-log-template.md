---
id: DELEGATION-LOG
title: "<Project Name> — Delegation Log"
version: 0.1.0
status: Draft
owner:
reviewers: []
created:
updated:
milestone: M8
category: Decision
priority: High
depends_on: []
required_by: []
related_documents:
  - INTENT-BRIEF
related_domains: []
related_features: []
related_decisions:
  - ADR-0008
tags:
  - delegation
risk: Medium
complexity: Low
---

# Delegation Log

Save this file as `knowledge/decisions/DELEGATION-LOG.md`. A project that
uses delegated review has exactly one (`ADR-0008` rule 7).

Rules:

- Rows are never edited or deleted. A correction, or the owner's later
  verdict, is a new row that names the old one.
- A row and the full text it cites are saved in the same commit.
- Log assumed answers, preferences, escalations, reviews, proxy approvals,
  changes to the brief and release approvals. Ordinary *Cited* answers don't
  need a row.
- An *Assumed* row cites the builder's evidence and the moderator's check.
  Both exist before the answer is built.
- For anything sent to the owner, save the exact message and the exact
  reply, and cite both.
- "I don't know" is never recorded as agreement.

This is a living log, never Frozen. Its own `status` stays `Draft`.

**Full texts are kept in:** `<knowledge/decisions/delegation/, or "outside
this repository, by the owner">`

**Builder skills kept out of the proxy and moderator by:** `<the agent tool,
or instruction only>` (`ADR-0009` rule 7)

## Entries

| ID | Date | Slice and round | Question | Decision | Basis | Who decided | Full text |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DEL-001 | | `<FEAT-XXX>`, spec, round 1 | | | | | |

**Basis:** `Cited` · `Preference, ask first` · `Preference, show later` ·
`Fact to look up` · `Assumed` · `Escalated` · `Review`.
**Who decided:** `owner`, `proxy` or `moderator` (for its own review), or
`pending`. Never write the owner's name for a proxy's answer. Where the
owner accepted a recommendation they couldn't judge, the decision says
`accepted on recommendation`.
