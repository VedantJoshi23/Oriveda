---
id: ADR-0008
title: Delegated Review — Letting an Agent Answer for the Owner
version: 0.1.0
status: Draft
owner: Architecture
reviewers: []
created: 2026-12-28
updated: 2026-12-28
milestone: M8
category: Decision
priority: High
depends_on:
  - OV-000
  - ADR-0005
  - ADR-0007
required_by: []
related_documents:
  - OV-001
  - OV-008
related_domains: []
related_features: []
related_decisions:
  - ADR-0006
tags:
  - governance
  - agents
  - review
risk: High
complexity: Medium
---

# ADR-0008 — Delegated Review: Letting an Agent Answer for the Owner

*Draft: nothing here binds until this ADR is Frozen.*

### Context

Oriveda assumes a human owner is present throughout a project. The owner
acknowledges the claims a slice relies on, can override a rigor tier, and
must agree before a tier moves down (`ADR-0005`).

Some owners don't work that way. One reports running three projects like
this: full attention during discovery, then three agents for the rest. A
**builder** does the work, a **proxy** answers and critiques on the
owner's behalf for two or three rounds, and a **moderator** supervises
those rounds. We have no measurements of how well this worked.

Oriveda has no rules for this, which leaves four problems:

- **False records.** If a proxy's approval is recorded as the owner's, it
  is fabricated provenance, which `ADR-0007` rule 4 forbids.
- **Invented intent.** A proxy knows only what the owner wrote down.
  Beyond that it guesses, and the guess looks like an answer.
- **Weak agreement.** Agents running on the same model can share blind
  spots. Their agreement is not independent evidence.
- **No stopping rule.** A fixed number of rounds ends the discussion
  whether or not the question was settled.

### Options Considered

- **Require the human at every gate (status quo).** The records stay
  honest and the authority is clear. But owners who delegate anyway do it
  outside the framework, where nothing is recorded.
- **Let the proxy act as the owner everywhere.** This is the fastest
  option. But the costliest decisions then rest on a guess about intent,
  and nobody accountable has seen them.
- **Drop the proxy and let the builder decide alone.** This is simpler
  and cheaper. But it loses the second look, and the builder's
  assumptions go unchallenged.
- **Bounded delegation (chosen).** The proxy acts within intent the owner
  has written down, some decisions stay with the owner, and every
  delegated approval is labelled as one. This costs one more document at
  discovery, a log, and the tokens for two more agents.

### Decision

**An owner may delegate review to a proxy agent, within written intent.
The proxy never decides what is reserved for the owner, and its decisions
are never recorded as the owner's.**

Delegation is opt-in per project. Without it, nothing changes.

**1. The intent brief comes first.** Discovery ends with a short brief,
at `knowledge/discovery/INTENT-BRIEF.md` in the target project. It holds:

- the goals, and what success looks like;
- priorities, in order, for when goals conflict;
- non-negotiables and things explicitly not wanted;
- "ask me if…" triggers, which add to the reserved list in rule 3.

An agent may interview the owner and draft it, but only the owner
approves or changes it. Delegation starts once it is approved.

**2. Every proxy answer has a stated basis.**

| Basis | Meaning | What happens |
| --- | --- | --- |
| **Cited** | The brief or a Frozen spec answers the question | Answer with the reference and continue |
| **Assumed** | Neither covers it, and the choice is cheap to reverse | Log it, list it as an open question in the slice's spec, and continue |
| **Escalated** | The decision is reserved, a trigger applies, or a wrong guess is costly to reverse | Ask the owner. Work that depends on it waits; other work continues |

A proxy's answer is not evidence of what the owner wants. It never raises
a claim's confidence under `OV-000`.

**3. Some decisions are reserved for the owner:**

- approving or changing the intent brief;
- freezing or amending the Constitution or any High-tier spec;
- lowering a rigor tier;
- waiving a failed check;
- approving a release, including any `ADR-0005` rule 5 deferral;
- anything matching an "ask me if…" trigger.

For Medium- and Low-tier work, the proxy may acknowledge claims for the
`ADR-0005` rule 3 confidence gate, and may freeze specs, when its basis
is *Cited*. High-tier claims need the owner's acknowledgement.

**4. The roles stay separate.**

- The proxy and the moderator each start in a fresh context. They get the
  brief, the relevant specs, the change and the question, but not the
  builder's private reasoning.
- They don't load skills or hooks meant to shape how the builder works.
- Neither edits the work under review.

**5. The moderator rules on evidence, not argument.** It checks:

- each acceptance criterion against test output or observed behavior;
- `oriveda check boundaries`, where the project uses the engine;
- that every *Cited* answer is supported by the text it cites;
- that no reserved decision was taken by the proxy.

It works from command output, not from the builder's summary of it. A
check that couldn't run is reported as not run, never as passed.

**6. Rounds stop on agreement, with a soft limit of five.** A review ends
when the builder, proxy and moderator agree and no check is failing.
Agreement can't override a failed check, because waiving one is reserved
for the owner (rule 3). If they still disagree after five rounds, they are
treated as deadlocked. The moderator escalates to the owner with each
position and its evidence, and may not settle it by picking a side. The
owner can decide, or allow more rounds.

**7. Records name who decided.** Each target project that delegates keeps
one log, at `knowledge/decisions/DELEGATION-LOG.md`. It records assumed
answers, escalations and proxy approvals. Ordinary *Cited* answers don't
need a row. Each row has the date, the question, the decision, its basis,
who decided (`proxy` or `owner`), and the owner's later verdict, if any.

In a spec's `reviewers` field, a proxy is written as `Proxy agent`, never
as the owner's name.

**8. The owner gets a digest, not a transcript.** At the end of each
slice it lists, in this order: decisions needed, assumptions made, specs
the proxy froze, and checks that failed or didn't run. Before a release,
the owner confirms or overturns every assumption that affects shipped
behavior.

### Consequences

- **Easier:** an owner can step back after discovery without the project
  losing track of who decided what. Owner attention goes to the few
  decisions that need it.
- **Harder:** discovery asks more of the owner, because a thin brief
  means more escalations. Each slice costs more tokens. The log is one
  more thing to keep current.
- **Risk — rubber-stamping:** an owner may confirm the digest unread.
  Oriveda can record that the owner confirmed it, but not that they read
  it.
- **Risk — stretched citations:** a proxy may cite the brief for
  something it doesn't say. Rule 5 has the moderator check this, but the
  moderator can share the proxy's blind spots.
- **Risk — unenforced rules:** these rules depend on agents following
  them. No tool checks them yet.

### Settled During Drafting

The owner decided these on 2026-12-28:

1. The proxy may freeze both Low- and Medium-tier specs (rule 3).
2. Rounds run until the agents agree, with a soft limit of five, after
   which the owner is asked (rule 6).
3. Running the proxy or moderator on a different model from the builder
   is optional. It may catch more shared blind spots, but not every owner
   has access to a second model.

### Required Updates

To apply in the change that freezes this ADR, not before:

- `ADR-0005`: note that rule 3's owner acknowledgement may be delegated
  under this ADR.
- `OV-001` and `PRM-DISCOVERY`: produce the intent brief when the owner
  chooses to delegate.
- `PRM-FEATURE` and `PRM-REVIEW`: load the brief and apply rules 2 to 7.
  The `OV-008` catalog stays at seven prompts.
- New templates for the intent brief and the delegation log.
- `.oriveda/taxonomy.yaml` and `.oriveda/glossary.yaml`: the two new
  document IDs, and the terms *proxy*, *moderator* and *intent brief*.
- Root `README.md`, `.oriveda/knowledge_graph.md` and
  `changelog/changelog.md`: register this ADR. Its obligations for
  consuming projects are none unless they opt in.

### Revisit Criteria

- **Trial before freezing:** run one real slice this way. The owner
  answers the same questions without seeing the proxy's answers, then the
  two sets are compared. Mismatches on *Cited* answers mean the rules are
  too loose; mismatches on *Assumed* ones show what the brief lacks.
- **Too loose:** owners often overturn proxy decisions at release.
- **Too tight:** escalations interrupt the owner so often that delegating
  saves no attention.
- **Checkable by tool:** if the log proves useful, consider having
  `scripts/validate.py` check it for reserved decisions made by a proxy.
