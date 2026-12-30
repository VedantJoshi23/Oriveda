---
id: ADR-0008
title: Delegated Review — Letting an Agent Answer for the Owner
version: 1.0.0
status: Frozen
owner: Architecture
reviewers:
  - Vedant
  - Oriveda AI
created: 2026-12-28
updated: 2026-12-30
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
  - ADR-0009
tags:
  - governance
  - agents
  - review
risk: High
complexity: Medium
---

# ADR-0008 — Delegated Review: Letting an Agent Answer for the Owner

*Opt-in: these rules bind only a project whose owner has chosen delegated
review.*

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
- where the idea came from, with any guide, document, example or product
  behind it, read before the brief is approved;
- what the owner has direct experience of, which decisions they can judge,
  and which they would rather leave to a recommendation;
- priorities, in order, for when goals conflict;
- non-negotiables and things explicitly not wanted;
- "ask me if…" triggers, which add to the reserved list in rule 3.

An agent may interview the owner and draft it, but only the owner
approves or changes it. Delegation starts once it is approved. Each change
raises the brief's version and is logged (rule 7), and the proxy rechecks
earlier answers that cited the changed part.

**2. Every proxy answer has a stated basis.**

| Basis | Meaning | What happens |
| --- | --- | --- |
| **Cited** | The brief or a Frozen spec answers the question | Answer with the reference and continue |
| **Preference** | Neither covers it, and the owner or a user would notice if it were different: what they see, which of their data is used, what the product does by default, what it remembers, how it words things. A technical reason doesn't change this | Ask the owner, or show them, as below |
| **Fact to look up** | The answer exists outside the project, such as a file's real layout or what a code means | Find a source. Without one, mark it unconfirmed and list it in the digest. Never guess it, and don't ask the owner unless they would know |
| **Assumed** | Neither covers it, it is a technical choice, it is cheap to reverse, and it has passed the check below | Log it with its evidence, list it as an open question in the slice's spec, and continue |
| **Escalated** | The decision is reserved, a trigger applies, or a wrong guess is costly to reverse | Ask the owner. Work that depends on it waits; other work continues |

**The proxy doesn't assume from what it already knows.** It asks the
builder to find something out, and says what result would change the
answer. The builder returns evidence and the proxy decides. The answer
counts as *Assumed* only once the moderator has checked that evidence and
written, before it is built, that nobody would notice a different answer.
Until then it is a preference.

Preferences are sorted by what a wrong guess would cost:

- **Ask first** if the choice changes a result, changes which data is used,
  hides something from the user, or is hard to change later. These go to
  the owner in one short batch before the slice is built. The proxy reads
  the builder's full list of questions before the batch goes out.
- **Show later** if it is smaller than that. The builder uses the
  recommendation, logs it as provisional, and lists it in the digest.

One that comes up during the build follows the same split. If it must be
asked, only the work that depends on it waits. Questions are in plain
words, each with a recommendation and the best reason against it. When it
isn't clear whether a choice is a preference or technical, it is a
preference.

A proxy's answer is not evidence of what the owner wants. It never raises
a claim's confidence under `OV-000`.

**3. Some decisions are reserved for the owner:**

- approving or changing the intent brief;
- freezing or amending the Constitution or any High-tier spec;
- lowering a rigor tier;
- waiving a failed check;
- approving a release, including any `ADR-0005` rule 5 deferral;
- deciding what the proxy may decide, including when its authority over
  something starts or ends;
- adopting a companion skill outside Oriveda's recommended list, turning
  any skill on or off, and approving its hooks or network use (`ADR-0009`);
- anything matching an "ask me if…" trigger.

For Medium- and Low-tier work, the proxy may acknowledge claims for the
`ADR-0005` rule 3 confidence gate, and may freeze specs, when its basis
is *Cited*. High-tier claims need the owner's acknowledgement. The request
to freeze a High-tier spec lists the claims it rests on and their
confidence, so that the owner's approval covers both, and the log says so.

**4. The roles stay separate.**

- The proxy and the moderator each start in a fresh context. They get the
  brief, the relevant specs, the change and the question, but not the
  builder's private reasoning.
- They don't load skills or hooks meant to shape how the builder works.
- Neither edits the work under review. They may run tests and scripts that
  don't change it.
- When one of them suggests a change, the other reviews it.

**5. The moderator rules on evidence, not argument.** It checks:

- each acceptance criterion against test output or observed behavior;
- `oriveda check boundaries`, where the project uses the engine;
- that every *Cited* answer is supported by the text it cites;
- that no *Assumed* answer is really a preference or a reserved decision.
  For each one, it checks the evidence and writes down what the owner or a
  user would notice if the answer were different. Unless that is "nothing",
  the answer is a preference. This happens before the answer is built, also
  for one that comes up while fixing a fault. If part of an answer is
  visible, that part is a separate preference;
- that no reserved decision was taken by the proxy.

It works from command output, not from the builder's summary of it. A
check that couldn't run is reported as not run, never as passed. A fault is
reported to the owner as fixed only after the moderator has checked the
fix.

**6. Rounds stop on agreement, with a soft limit of five.** A review ends
when the builder, proxy and moderator agree and no check is failing.
Agreement can't override a failed check, because waiving one is reserved
for the owner (rule 3). If they still disagree after five rounds, they are
treated as deadlocked. The moderator escalates to the owner with each
position and its evidence, and may not settle it by picking a side. The
owner can decide, or allow more rounds. The spec and the build are separate
reviews, each with its own count. A new question raised during a review
doesn't restart it.

The log gives the round number of each review. For the build, the proxy
says whether it agrees with the whole change, not only with new answers.

**7. Records name who decided.** Each target project that delegates keeps
one log, at `knowledge/decisions/DELEGATION-LOG.md`. It records assumed
answers, preferences, escalations, reviews, proxy approvals, changes to the
brief and release approvals. Ordinary *Cited* answers don't need a row.
Each row has the date, the question, the decision, its basis and who
decided (`proxy` or `owner`).

The proxy's answer is saved in full, in its own words, not summarized by
the builder. Rows are never edited. A correction or an owner's later
verdict is a new row that points to the old one. A review or answer and its
row are saved in the same commit.

The exact text sent to the owner and the owner's exact reply are saved too,
and the row cites both. If the full answers can't be public, the log says
so, and the owner keeps them with their unedited history.

In a spec's `reviewers` field, a proxy is written as `Proxy agent`, never
as the owner's name.

**8. The owner gets a digest, not a transcript.** At the end of each
slice it lists, in this order: decisions needed, assumptions made, specs
the proxy froze, and checks that failed or didn't run. Before a release,
the owner confirms or overturns every assumption that affects shipped
behavior.

It is written in plain words, with a recommendation for each decision. For
a technical choice the owner can't judge, they may accept the
recommendation without assessing it. The log then says `accepted on
recommendation`, not `confirmed`. "I don't know" is never recorded as
agreement.

The moderator checks the exact message the owner will receive against the
log. If it is changed or shortened afterwards, it is checked again. If the
owner's reply could cover only some of the rows, the others stay open until
the owner confirms them.

### Consequences

- **Easier:** an owner can step back after discovery without the project
  losing track of who decided what. Owner attention goes to the few
  decisions that need it.
- **Harder:** discovery asks more of the owner, because a thin brief
  means more escalations, and each slice starts with a batch of
  preferences. Each assumption costs the builder a check. Each slice costs
  more tokens. The log is one more thing to keep current.
- **Risk — rubber-stamping:** an owner may confirm the digest unread.
  Oriveda can record that the owner confirmed it, but not that they read
  it.
- **Risk — stretched citations:** a proxy may cite the brief for
  something it doesn't say. Rule 5 has the moderator check this, but the
  moderator can share the proxy's blind spots.
- **Risk — self-checked evidence:** the builder looks into its own
  proposal, and all agents may run on the same model. The moderator's check
  reduces this, but doesn't remove it.
- **Risk — leading recommendations:** an owner may accept whatever is
  recommended. Rule 2 asks for the best reason against each one, which may
  not be enough.
- **Risk — unenforced rules:** these rules depend on agents following
  them. No tool checks them yet.

### First Trial

A consuming project built one feature this way on 2026-12-28. Its builder
wrote the report, and was part of what was tested.

- **The moderator was worth its cost.** It rejected the work twice while
  every automated check passed. It caught a crash, out-of-date data shown
  without a notice, and a change only the owner could approve.
- **The proxy guessed badly.** Of 11 answers that could be compared with
  the owner's, it matched 3 of 4 *Cited* and 2 of 7 *Assumed*. Most of the
  *Assumed* mismatches were product preferences.
- **Discovery missed the main source.** The guide behind the idea surfaced
  only after the build. Nobody had asked where the idea came from.
- **The log was unreliable.** The builder shortened answers, changed rows
  without marking them, and once credited a decision to the wrong agent.
- **The round limit held.** The agents agreed after three rounds.
- **Cost:** about 673,000 tokens for the three other agents. The builder's
  own use wasn't measured.

This is one feature and a small sample. It can show that a rule failed,
not that one is reliable.

Version 0.2.0 changes rules 1 to 5, 7 and 8 in response. The owner
approved those changes after reading the trial report.

### Second Trial

The same project built a second, High-tier feature under version 0.2.0 on
2026-12-28 and 2026-12-29. An independent agent wrote the report, and the
builder added marked corrections. The owner had not yet answered the
digest, so rule 8 is only partly tested.

- **Rule 2 failed again.** Five answers logged as *Assumed* were wholly or
  partly preferences. The builder, proxy, moderator and independent agent
  all let them pass, although the rule already covered them. Only the
  owner's blind answers showed it.
- **The proxy still guessed badly.** Where the owner gave a firm answer, it
  matched 1 of 1 *Cited* and 1 of 7 *Assumed*, with one partial match. The
  two trials were scored differently, so this shows no trend.
- **Review found real faults** while every automated check passed,
  including limits that didn't work and rows that disappeared without a
  true notice. The moderator also passed three criteria wrongly.
- **The log was never edited,** which the git history confirms. Some rows
  were late.
- **The owner was asked too much:** 20 questions, besides 17 for the blind
  comparison. They accepted all 13 recommended preferences unchanged.
- **Cost:** roughly 1.2 to 1.5 million tokens without the builder's. The
  tool's numbers weren't reliable.

Version 0.3.0 changes rules 1 to 3 and 5 to 8 in response. The owner
approved those changes after reading the trial report.

### Third Trial

A consuming project built one ordinary Medium-tier slice under version
0.3.1 on 2026-12-30, without a blind comparison. An agent that took no part
in the work wrote the report. The project's own instructions asked for the
moderator's check of each *Assumed* answer before it was built, which
version 0.3.1 did not.

- **The owner accepted the result.** They marked all 3 *Assumed* answers as
  fine to assume, and the 15 smaller preferences as fine.
- **The first sorting still failed.** Of six answers first labelled
  *Assumed*, five were wholly or partly preferences. The proxy caught two.
  The builder caught one that the proxy and moderator had both accepted.
  The moderator caught the other two, one of them only after it was built.
- **Fewer questions:** three before the build, in one sitting. The owner
  called that adequate.
- **Review found real faults again:** three, while all 907 tests passed.
  The moderator checked the fixes in a browser.
- **The log was never edited,** which the git history confirms. But the
  owner had been sent shorter texts than the saved ones, one small
  preference never reached them, and a release approval had no row at first.
- **Cost:** about 460,000 tokens for the proxy and moderator. The builder's
  weren't measured.

Version 1.0.0 changes rules 2 and 5 to 8 in response. The owner proposed
that the proxy turn each assumption into a question for the builder, and
approved the other changes after reading the report. **That step and the
rules on exact texts have not been tried yet.** Nor have a deadlock, a
changed brief or a spec frozen by the proxy.

### Settled During Drafting

The owner decided these on 2026-12-28:

1. The proxy may freeze both Low- and Medium-tier specs (rule 3).
2. Rounds run until the agents agree, with a soft limit of five, after
   which the owner is asked (rule 6).
3. Running the proxy or moderator on a different model from the builder
   is optional. It may catch more shared blind spots, but not every owner
   has access to a second model.

On 2026-12-30, when freezing this ADR, the owner also decided:

4. The proxy doesn't assume from its own knowledge. It has the builder
   find out first (rule 2).
5. The ADR is frozen with that step untried, because delegation is opt-in
   and the step only makes the rules stricter.

### Required Updates

Applied in the change that froze this ADR:

- `ADR-0005`: note that rule 3's owner acknowledgement may be delegated
  under this ADR.
- `OV-001` and `PRM-DISCOVERY`: produce the intent brief when the owner
  chooses to delegate.
- `PRM-FEATURE` and `PRM-REVIEW`: load the brief and apply rules 2 to 7.
  The `OV-008` catalog stays at seven prompts.
- New templates for the intent brief and the delegation log.
- `.oriveda/taxonomy.yaml` and `.oriveda/glossary.yaml`: the new
  document IDs and the log's `DEL-NNN` rows, and the terms *proxy*,
  *moderator* and *intent brief*.
- Root `README.md`, `.oriveda/knowledge_graph.md` and
  `changelog/changelog.md`: register this ADR. Its obligations for
  consuming projects are none unless they opt in.

### Revisit Criteria

- **The next delegated slice must check the untried parts:** the builder's
  evidence for each assumption (rule 2) and the exact texts (rules 7 and
  8). In the digest, the owner marks any *Assumed* answer they would have
  wanted to be asked about or shown.
- **The proxy loses the right to assume** if the owner marks one that way,
  or if one is built before the moderator's check. The rule is then
  dropped, not reworded again.
- **Too loose:** owners often overturn proxy decisions at release.
- **Too tight:** escalations interrupt the owner so often that delegating
  saves no attention.
- **Checkable by tool:** if the log proves useful, consider having
  `scripts/validate.py` check it for reserved decisions made by a proxy.
