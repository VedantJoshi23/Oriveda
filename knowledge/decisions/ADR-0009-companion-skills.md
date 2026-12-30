---
id: ADR-0009
title: Companion Skills — Using Third-Party Agent Skills Alongside Oriveda
version: 1.1.0
status: Frozen
owner: Architecture
reviewers:
  - Vedant
  - Oriveda AI
created: 2026-12-28
updated: 2026-12-30
milestone: M8
category: Decision
priority: Medium
depends_on:
  - OV-000
  - OV-005
  - ADR-0005
  - ADR-0006
required_by: []
related_documents:
  - OV-008
related_domains: []
related_features: []
related_decisions:
  - ADR-0001
  - ADR-0003
  - ADR-0007
  - ADR-0008
tags:
  - skills
  - tooling
  - agents
risk: Medium
complexity: Low
---

# ADR-0009 — Companion Skills: Using Third-Party Agent Skills Alongside Oriveda

*Where a rule mentions a proxy, a moderator or the intent brief, it applies
only to projects that use delegated review (`ADR-0008`).*

### Context

Oriveda says what must be specified, decided and checked. It says little
about how an agent interviews an owner, debugs, audits security or
reviews an interface. Published agent skills cover that ground, and
several do it well. A Standard's Enforcement section (`OV-005`) often has
nothing better to name than "human review only", and a skill could fill
that gap.

Using them without rules causes four problems:

- **Competing sources of truth.** Some skills write their own glossary,
  decision records, product brief or specs, in their own locations.
- **Unclear authority.** A skill's instructions can contradict a Frozen
  spec, and an agent has no rule for which one to follow.
- **Hidden behavior.** Some install hooks that run without the agent
  choosing to. Some download programs or contact outside services.
- **Drift.** Skills change often. An unpinned skill can change how a
  project is built without any change in that project.

### Options Considered

- **Say nothing (status quo).** This costs no effort. But projects use
  skills anyway, and each one meets the problems above alone.
- **Bundle chosen skills into Oriveda.** Setup would be one step, with
  known versions. But the copies go stale quickly, every consuming project
  inherits tools it may not want, and Oriveda becomes responsible for
  other people's code.
- **Write Oriveda's own versions.** These would fit exactly. But it
  duplicates maintained work and takes effort away from the engine.
- **Point to skills, and have each project opt in.** Nothing arrives
  unasked. But it puts one more set of questions in front of an owner who
  has just started, and most would never turn on tools that would help.
- **Point to skills, on by default, under rules (chosen).** New projects
  start with the recommended skills at pinned upstream versions, and the
  owner turns off any they don't want. The cost is a list to maintain, and
  a higher bar for what goes on it.

### Decision

**New projects use Oriveda's recommended skills by default, at pinned
versions, and the owner can turn any of them off. Oriveda points to skills
and never bundles them. Frozen specifications outrank anything a skill
says.**

**1. On by default, pinned, and easy to turn off.** When Oriveda is added
to a new project, before Discovery starts, the agent:

1. reads the recommended list (rule 8) and picks the skills that apply; an
   interface skill, for example, waits until the project has an interface,
   and is set up the same way before the first slice that needs it;
2. tells the owner in one message what each skill is for, what it would
   need under rule 2, and how to turn it off;
3. installs them at the listed versions and records them, without waiting
   for a yes to each one;
4. checks that each skill has loaded. Some agent tools load a new skill
   only in a new session. If so, it asks the owner to start one before
   Discovery.

The record is a `companion_skills:` section in the project's
`knowledge/manifest.yaml`:

```yaml
companion_skills:
  - name: security-audit
    enabled: true
    source: https://github.com/cloudflare/security-audit-skill
    pin: ff8913ca900023b4b50b7d0db54fb9c321d7d29f
    purpose: Security reviews of High-tier slices
    hooks: none
    network: none   # its optional dependency check is not approved here
```

The owner turns a skill off at any time by saying so or by setting
`enabled: false`. The entry stays, so that no later session turns the
skill back on.

`pin` is a commit or a release version. Changing it is a reviewed change
like any other. `source` is the original repository, not a copy of it. A
workaround the skill needs is recorded in the same entry as its pin.

A skill the owner already has in their agent tool isn't installed twice.
It is recorded here only if the project relies on it, with the version the
owner has. If it has no version to pin, the entry says `pin: none`.

An existing project that upgrades Oriveda is told about the skills, but
none is turned on until its owner agrees. Skills outside the recommended
list always need the owner's choice. A proxy agent (`ADR-0008`) can't make
either choice.

**2. Hooks and network use still need a yes.** The default covers a
skill's instructions, not programs that run by themselves or contact
outside services. Skills start with `hooks: none` and `network: none`. The
owner is told which hooks a skill offers, what it downloads and what it
sends elsewhere, and what they approve or refuse is recorded in those two fields
when they answer. A skill that can't work without them stays off until they are approved.

**3. Frozen specifications win.** When a skill's advice conflicts with a
Frozen spec, the spec is followed. When it conflicts with a spec that
isn't Frozen, the spec may be revised, but not silently (`ADR-0005`). A
skill never changes a rigor tier, a gate, or what is reserved for the
owner.

**4. Knowledge stays in `knowledge/`.** A skill may help write content,
but the result goes where Oriveda keeps it:

| A skill wants to write | It goes to |
| --- | --- |
| Architecture decision records | `knowledge/decisions/` |
| Specs or product requirements | `knowledge/features/`, as a Feature Specification or spec card |
| A product or audience brief | The Discovery investigations, or the intent brief if the project delegates (`ADR-0008`) |
| Glossary terms | `knowledge/glossary.yaml`, in the same format as Oriveda's own `.oriveda/glossary.yaml` |
| Shortcuts marked in code comments | They may stay in the code. An architectural one also needs a Principle 7 entry |

If a skill can't work without its own file, that file is a derived copy.
It points to the specification it came from, and loses to it on any
conflict. A skill's own files, such as a sample threat model, are never
read as the project's documents.

**5. Skill output is evidence, with a confidence.** Under `OV-000`:

- a finding someone can reproduce, by running a command or following a
  source location, may be Fact;
- an agent's judgement is Inference at most;
- a clean result means "nothing found", and is never Fact. A clean scan
  counts only after a test file with known faults shows that the scanner
  works;
- a suggested fix is a proposal. It is tested against other forms of the
  same fault before the fault is called fixed.

**6. Skills plug into places that already exist.** A Standard may name a
skill or its checker under Enforcement, and `PRM-REVIEW` then includes the
result. Only a check named there can block a merge or a freeze. A skill's
own pass mark doesn't replace the project's checks, and every finding is
read, including those the skill hides by default or drops as out of scope.
The `OV-008` catalog stays at seven prompts.

**7. Builder skills stay with the builder.** In a delegated project, a
skill that shapes how code is written isn't loaded into the proxy or
moderator (`ADR-0008` rule 4). If it can't be kept out, it isn't used in
that project. The log says whether the agent tool enforced this or the
agents were only told.

**8. Recommended only after use.** Oriveda's list of recommended skills
lives in `.oriveda/companion-skills.yaml`, not in this ADR, so it can
change without amending a decision. Being on it means being on by default,
so a skill joins only after it has been used on one real slice, with a
short note of what it caught, what it cost and what it got wrong. It
leaves when it is abandoned upstream, or when a better one replaces it.

**9. No emoji.** Replies, reports, specs, code comments and commit
messages written with a skill contain no emoji or emoticons, even when the
skill's own format asks for them. Plain words or numbering replace them:
`Q1` and `Recommended:`, or `Pass` and `Fail`. The skill's files are not
edited, so the pin stays valid. The exception is a product whose own
content needs emoji.

### Candidates

These were read on 2026-12-28. `grilling` and `security-audit` have each
been used on a real slice, so they have met rule 8 and are on the
recommended list. **The others are candidates only, and none of them is on
by default.** Benchmarks their authors publish are not
counted as evidence here.

| Candidate | Would help with | Watch for |
| --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) (`grilling`, `tdd`, `diagnosing-bugs`) | Interviewing the owner in Discovery, tests, debugging | `domain-modeling` and `to-spec` in the same set write glossaries, decision records and specs to their own locations (rule 4). `grilling` puts emoji in its question format (rule 9) |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Security Standard; High-tier slices. Separate agents try to disprove each finding | Uses many agents. Its full audit needs a sandbox to run target code. Its optional dependency check sends public package names and versions to outside services, after asking |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Keeping changes small | Its hooks load it into every subagent by default. `PONYTAIL_SUBAGENT_MATCHER` limits that (rule 7) |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Accessibility Standard and interface quality, through a rule-based checker that runs in CI | Writes `PRODUCT.md` and `DESIGN.md`. Its hook can download a program on the first edit. Has optional telemetry. Its critique report format uses emoji (rule 9) |

Two others were considered and left out.
[Nutlope/hallmark](https://github.com/Nutlope/hallmark) overlaps with
Impeccable, and suits new marketing pages more than product work.
[ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) shapes how
replies read, which is a personal choice, not a project one.

### First Trial

A consuming project used `grilling` for Discovery on 2026-12-28. This is
its rule 8 note, from a report by the project's builder agent:

- **Caught:** a condition that became a stricter test, and the limits,
  priorities and "ask me if…" triggers the reviewers relied on.
- **Cost:** three rounds of questions for the owner. Tokens weren't
  measured.
- **Got wrong:** its format uses emoji. It asks until nothing is assumed,
  which works against delegating. It doesn't ask where an idea came from or
  what the owner can judge, so the agent has to (`ADR-0008` rule 1). It
  couldn't be loaded in the session that installed it.

Rules 1, 3, 4 and 7 held for this one skill, with a correction for emoji.
Rules 2, 5 and 6 weren't really tested, because `grilling` has no hooks,
needs no network and reports no findings.

This led to the loading check and the note on already installed skills in
rule 1. The owner approved both after reading the trial report.

### Second Trial

The same project used `security-audit` on 2026-12-28 and 2026-12-29, for
one focused review of a High-tier feature. This is its rule 8 note, from a
report by an independent agent:

- **Caught:** two real faults that automated checks and the moderator had
  missed, both ways for a small file to use up memory or time. No false
  findings.
- **Cost:** about 151,000 tokens and under three minutes.
- **Got wrong:** its fix for the more serious fault wasn't enough. It
  passed the change and hid the lesser finding by default. It read its own
  sample threat model as the project's.
- **Use it for:** High-tier slices. Its full audit, sandbox and dependency
  check weren't tried.

Rules 4, 5, 7 and 9 held, and so did the tested parts of 1, 2 and 6.
Nothing ran or contacted an outside service without the owner's yes, as far
as the report shows. Still untested: skills on by default in a new project,
turning one off, approved hooks or network use, and a conflict with a
Frozen spec.

Version 0.4.0 changes rules 2 and 4 to 7 in response. The owner approved
those changes after reading the trial report.

### Third Trial

A second consuming project, an existing one, opted in to `security-audit`
and `impeccable` on 2026-12-29 and 2026-12-30.

- **`security-audit`, full audit:** most of its findings held up when a
  second agent checked them. It used 45 agents, about 53 US dollars at list
  price. It counted 1 route where there were over 100 and so left out a
  pass, took its own sample threat model for the project's again, and kept
  out-of-scope results out of its final report.
- **`impeccable`:** its scanner found planted faults, but reported nothing
  on four pages that wrongly looked empty, before or after the fix. On
  another page it found text that was too small. Its design guidance wasn't
  used. It stays off the recommended list.
- **Rules:** the owner approved one advisory lookup and one download and
  refused a hook, and that held (rule 2). Rules 4, 5, 8 and 9 held. Turning
  a skill off and a conflict with a Frozen spec are still untested.

Version 1.1.0 changes rules 1, 5 and 6 in response. The owner approved
those changes after reading the trial's notes.

### Consequences

- **Easier:** Standards can name real enforcement. Projects can use good
  tools without losing track of where knowledge lives or who has
  authority.
- **Harder:** each skill has to be read before adoption and reviewed
  again when its pin moves. Redirecting a skill's output takes explicit
  instruction, because the skill's own text says otherwise.
- **Risk — unread defaults:** an owner may not notice what was turned on.
  Rule 1's message and the manifest make it visible, and rule 2 keeps the
  most intrusive parts off.
- **Risk — conflicting instructions:** an agent may follow the skill over
  the spec. Rule 3 gives the answer, but nothing enforces it.
- **Risk — supply chain:** a skill is instructions and code from someone
  else. Pinning stops silent changes. It doesn't make the pinned version
  safe.
- **Risk — too many skills:** each one adds instructions to the agent's
  context, and several at once can pull in different directions.

### Settled During Drafting

The owner decided these on 2026-12-28:

1. Recommended skills are on by default in new projects, and the owner can
   turn them off (rule 1).
2. One real slice is enough to recommend a skill, because removing one
   from the list is easy (rule 8).
3. A target project's glossary lives at `knowledge/glossary.yaml` (rule 4).
4. `scripts/validate.py` will check the `companion_skills:` section, but
   only after the trial, once the format has settled.
5. Output written with a skill contains no emoji (rule 9). The owner added
   this during the first trial.

On 2026-12-29, when freezing this ADR, the owner also approved:

6. A skill the owner already has isn't installed twice (rule 1).
7. A skill that doesn't apply yet is set up before the first slice that
   needs it (rule 1).

### Required Updates

Applied in the change that froze this ADR:

- `.oriveda/companion-skills.yaml`: create it, with only the skills that
  have met rule 8.
- The setup prompt in the root `README.md`: add the rule 1 step before
  Discovery, and the rule 9 instruction.
- `scripts/validate.py`: check each `companion_skills:` entry, for example
  for a missing `pin`.
- `OV-006`, and a new glossary template: give a target project's glossary
  its home at `knowledge/glossary.yaml`.
- `OV-005`: note that Enforcement may name a companion skill.
- `PRM-REVIEW`: include results from skills named under Enforcement.
- `ADR-0008`: add to the decisions reserved for the owner: adopting a
  skill outside the list, turning one on or off, and approving hooks or
  network access.
- `.oriveda/glossary.yaml`: *companion skill*.
- Root `README.md`, `.oriveda/knowledge_graph.md` and
  `changelog/changelog.md`: register this ADR. It puts no
  obligation on existing projects.

### Revisit Criteria

- The first new project to start with skills on by default, and the first
  approved hook. Neither has been tried, so check rules 1 and 2 then.
  Approved network use has been tried once.
- Owners often turn off the same skill. It shouldn't be on by default.
- Skills keep writing outside `knowledge/` despite rule 4. The rule then
  needs a tool to enforce it.
- No skill earns a recommendation after two target projects. The list
  isn't worth keeping.
- Agent tools gain a standard way to pin skills and limit what they can
  do. Rules 1 and 2 should then use it.
