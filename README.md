# Oriveda

> **Engineering the Future, Deliberately.**

**▶ New here? [Watch the 2½-minute interactive introduction](https://vedantjoshi23.github.io/Oriveda/)**, or [read it as a page](https://vedantjoshi23.github.io/Oriveda/?read).

Oriveda is an engineering knowledge framework for building software with AI agents: **specs before code, evidence before specs.** Every architectural claim traces back to a source and a confidence score. Every decision is written down before it's implemented, not reconstructed afterward from commit history and chat logs.

It works whether you're starting from nothing but an idea, or reverse-engineering an existing codebase, PRD, Figma file, or competitor site — Oriveda's Knowledge Acquisition protocol builds a checklist of what it knows, how confident it is, and where each fact came from, then asks only for the specific evidence that's missing.

**How did a website prompt turn into an engineering methodology?** Read the [origin story](ORIGIN.md).

---

## Why Oriveda

Most "spec-driven" tooling assumes you're starting greenfield with a clean PRD. Real projects rarely look like that — you inherit a half-documented repo, a pile of screenshots, an old README, and someone's memory of what the client asked for. Oriveda is built for that case:

- **Evidence-based Knowledge Acquisition.** Every extracted fact carries a confidence score and a citation to its source — `"Orders have a status field — 99% confidence, from source code"` vs. `"Wishlist exists — 70% confidence, inferred from a screenshot"`. Nothing gets asserted without a trail back to why it's believed.
- **Knowledge outlives implementation.** Specifications are the durable asset; code is the disposable output. If code and docs ever disagree, the specification is treated as correct and the implementation is the thing that's wrong.
- **Humans and AI read the same documents.** No tribal knowledge living only in a chat transcript — one set of specifications, structured so both a person and a coding agent can act on them directly. The prompt catalog (`OV-008`) adds no knowledge of its own: each prompt only points at those specifications by ID.
- **Milestone-driven, not all-at-once.** Discovery → Constitution → Architecture → Standards → Domains → Features → Prompts → Implementation, in that order, deliberately — implementation is the *last* milestone, not the first.

---

## Vision

Modern software projects often lose knowledge faster than they gain code.

Architecture decisions disappear into chat conversations.
Business rules become hidden inside implementations.
Documentation becomes outdated.
AI assistants lose context across sessions.

Oriveda exists to solve this problem.

Every important engineering decision should be:

- Discoverable
- Explainable
- Versioned
- Traceable
- Reusable
- Understandable by both humans and AI

The implementation is merely one consumer of this knowledge.

---

## Core Philosophy

Oriveda is built on one simple belief:

> **Knowledge outlives implementation.**

Code changes.

Frameworks change.

Programming languages change.

Engineering principles should not.

The objective is to preserve engineering knowledge independently of technology choices.

---

## The Oriveda Principles

### Principle 1

**Knowledge outlives implementation.**

Knowledge should survive framework migrations, language changes and complete rewrites.

---

### Principle 2

**Every decision should be discoverable.**

Architectural decisions should never exist only in conversations.

---

### Principle 3

**Every specification has one purpose.**

A specification should have a single responsibility and a clearly defined owner.

---

### Principle 4

**Documentation is executable knowledge.**

Documentation is not historical record.
A **Frozen** specification is the authoritative description of how a system should behave: when code disagrees with it, the code is wrong.
A specification that is not yet Frozen informs the code without binding it. A disagreement with one is a *divergence*, which is logged and reconciled, and either side may change. See `ADR-0005`.

---

### Principle 5

**Humans and AI consume the same knowledge.**

Every specification should be understandable by both human engineers and AI engineering agents.

---

### Principle 6

**The framework evolves independently of products.**

Oriveda is reusable across multiple products and domains.

---

### Principle 7

**Every architectural shortcut is intentional.**

Shortcuts are acceptable only when documented together with their rationale and future migration strategy.

---

### Principle 8

**Consistency beats cleverness.**

Predictability creates maintainability.

---

## Quickstart

Oriveda governs a target project through a bootstrap file that lives in *that* project's own repo, with this framework pulled in as a git submodule — nothing here needs to be installed to start. Later, the optional `oriveda` engine (`engine/`) checks your code against your specs. From within your project, give your coding agent this:

```text
You are setting up this project to be governed by the Oriveda engineering
framework (https://github.com/VedantJoshi23/Oriveda). Add it as a git
submodule at .oriveda-framework/. Set up its companion skills (ADR-0009
rule 1) and tell me what you turned on. Then start with PRM-DISCOVERY: ask me
what evidence I have about this project (existing code, a PRD, Figma,
screenshots, a video — anything) and begin Knowledge Acquisition from
whatever I actually have.
```

See [Getting Started With a New Project](#getting-started-with-a-new-project) below for the full setup prompt and what each step does.

---

## Repository Structure

```text
oriveda/
│
├── .oriveda/
│   ├── schemas/
│   ├── companion-skills.yaml
│   ├── glossary.yaml
│   ├── knowledge_graph.md
│   ├── manifest.yaml
│   └── taxonomy.yaml
│
├── changelog/
├── examples/
│
├── knowledge/
│   ├── architecture/
│   ├── constitution/
│   ├── decisions/
│   ├── discovery/
│   ├── domains/
│   ├── features/
│   ├── prompts/
│   └── standards/
│
├── engine/
├── scripts/
├── site/
├── templates/
│
├── LICENSE
└── README.md
```

`scripts/validate.py` mechanizes the Validation Layer: it checks this
repository's specifications, or a target project's with `--root`
(`ADR-0004`). A target project whose specs predate Oriveda can declare
its own lifecycle words, Constitution path and advisory documents in an
optional `validator:` section of its `knowledge/manifest.yaml`
(`ADR-0004` v0.2.0). `.oriveda/companion-skills.yaml` lists the
third-party skills new projects start with (`ADR-0009`). `engine/` is the `oriveda` CLI (`ADR-0006`), which checks
a codebase against its specifications; see `engine/README.md`.
`site/` is the interactive introduction, a static page published to
GitHub Pages by `.github/workflows/pages.yml`; it summarizes this README
and adds no knowledge of its own. Its voice-over is generated from the
page's narration lines by `scripts/build_site_narration.py`.
`.oriveda/knowledge_graph.md` is a Mermaid diagram
rendered from every specification's own frontmatter, updated by hand at
each milestone checkpoint (see the file itself for the maintenance rule).
There is no standalone Vision layer or folder: vision-type evidence is
acquired by `OV-000` and synthesized by `OV-001`'s `business-vision`
investigation — a separate artifact was considered and deliberately not
built (see Knowledge Hierarchy below).

---

## Knowledge Hierarchy

Oriveda organizes engineering knowledge into multiple layers.

```text
Discovery       (OV-000, OV-001 — M1)
        │
        ▼
Constitution    (OV-002 — M2)
        │
        ▼
Architecture    (OV-003, OV-004 — M3)
        │
        ▼
Standards       (OV-005 — M4)
        │
        ▼
Domains         (OV-006 — M5)
        │
        ▼
Features        (OV-007 — M6)
        │
        ▼
Prompts         (OV-008 — M7)
        │
        ▼
Implementation  (M8)
```

Decisions (`ADR-XXXX`) are cross-cutting, not a final layer — one may be
recorded at any point where a significant, revisitable choice is made.

Each layer builds upon the previous one.

---

## Getting Started With a New Project

Oriveda governs a project via a **bootstrap file** that lives in *that
project's own repository* — never here (see `ADR-0001`, `ADR-0002`). The
bootstrap file makes any coding agent working in that project
automatically follow Oriveda's protocols: which `PRM-*` prompt applies,
what the Constitution's Laws are once frozen, which Standards bind a
given change — without you having to paste a protocol document into every
session.

To set one up, give your coding agent the prompt below **from within your
target project** (not from this repository). It works whether or not your
project already has a repository or any code — Oriveda itself started
with framework knowledge and no product code, and reached implementation
(M8) only much later. If you have nothing but an idea, the agent
initializes a fresh workspace first; that workspace can become your real
product repository later, or simply hold documentation until it does.

```text
You are setting up this project to be governed by the Oriveda engineering
framework (https://github.com/VedantJoshi23/Oriveda).

1. If this directory is not already a git repository, run `git init`.
   A project doesn't need existing code to start — only a place to keep
   Oriveda's own artifacts (evidence log, and later Constitution,
   Architecture, Domain and Feature specs) as they're produced.

2. Add Oriveda as a git submodule at `.oriveda-framework/`:
     git submodule add https://github.com/VedantJoshi23/Oriveda.git .oriveda-framework

3. Create a bootstrap file at this project's root (name it `CLAUDE.md`,
   or `AGENTS.md` if you use a different agent — create both if you use
   more than one). It must:
   - State that this project follows Oriveda, and point to
     `.oriveda-framework/knowledge/prompts/OV-008-prompt-library-protocol.md`
     for the full prompt catalog.
   - Instruct: before any action, identify which PRM-* prompt applies
     to the current task and load the specs it points to, marking each
     as Frozen or Draft. Frozen specs bind the work. Draft specs inform
     it, and any disagreement with one is logged as a divergence
     (ADR-0005). Never restate their content into this bootstrap file.
   - Once this project has a frozen Constitution
     (`knowledge/constitution/` in this project, not the submodule),
     point to it and state its Laws must never be silently violated.
   - State clearly that this file is a pointer, not a copy — if it starts
     accumulating restated rules instead of references, that's a mistake
     to fix, not a convenience to keep.

4. Mirror Oriveda's own `knowledge/` layout in this project (discovery,
   constitution, architecture, standards, domains, features, decisions),
   empty for now — this is where this project's own specs will live as
   each milestone produces them. These are this project's artifacts, not
   Oriveda's; they use this project's own DOM-/FEAT-/STD-/ADR- naming,
   not Oriveda's OV- numbering.

5. Set up companion skills (`ADR-0009`), without waiting for a yes to each:
   - Read `.oriveda-framework/.oriveda/companion-skills.yaml` and pick the
     skills whose `applies_when` is true now.
   - Tell me in one message what each is for, what it would need beyond
     its instructions, and how to turn it off. Leave its hooks and network
     access off unless I approve them.
   - If I already have a skill in my agent tool, use that one. Otherwise
     read it, then copy its folder at the listed `pin` into this project's
     skills folder for my agent tool. Don't use an installer that adds
     hooks.
   - Record each under `companion_skills:` in this project's
     `knowledge/manifest.yaml`, in the format `ADR-0009` rule 1 shows.
     Create the file if needed.
   - Check that each skill has loaded. If it needs a new session, ask me
     to start one before you continue.
   - Add to the bootstrap file: follow `ADR-0009` when using any skill;
     follow the listed `instructions` for each; before each slice, check
     the list for skills that now apply; and use no emoji in anything you
     write, even if a skill's format asks for them.

6. Once set up, begin with `PRM-DISCOVERY`
   (`.oriveda-framework/knowledge/discovery/
   OV-000-knowledge-acquisition.md` and `OV-001-discovery-protocol.md`):
   ask me what evidence I have about this project (existing code, a PRD,
   Figma, screenshots, a video — anything), and start Discovery from
   whatever I actually have. Don't assume a repository full of code is
   required.
```

This prompt is intentionally generic — it makes no assumptions about your
domain, stack, or how much (if anything) already exists. See `examples/`
in this repository for published worked demonstrations;
see `knowledge/decisions/ADR-0002-example-sandbox-separation.md` for why
that folder only ever holds publishable source material.

**You don't need every milestone finished before writing code.** The
recommended default (`ADR-0005`) is a walking skeleton: run M1–M7 only
as deep as one feature needs, build that feature, then deepen the specs
with what the build taught you. Specs and code then advance together,
feature by feature. The Constitution and any High-risk spec (domain
boundaries, data ownership, auth, payments) are always Frozen before
code that touches them.

**Companion skills are on by default.** A new project starts with the
skills in `.oriveda/companion-skills.yaml` that apply to it, at pinned
versions. To turn one off, tell your agent or set `enabled: false` in
`knowledge/manifest.yaml`. Hooks and network access stay off until you
approve them, and Frozen specs outrank anything a skill says (`ADR-0009`).

**Delegated review is optional.** If you want to step back after
Discovery, tell your agent to use delegated review (`ADR-0008`). You approve
a short intent brief, then a proxy agent answers within it and a moderator
checks the work. Costly decisions still come to you, every delegated answer
is logged under the agent's name, and each slice ends with a short digest. It
costs more tokens.

**Upgrading Oriveda later.** Moving the submodule pointer can bring new
obligations. Each changelog section lists them under "Obligations for
consuming projects". Existing work that breaks a newly arrived rule is
logged as a dated adoption entry in the divergence log in the same
change, not treated as an instant breach (`ADR-0007`).

**Check the code against the specs.** Once a Domain Specification's §7
carries an `oriveda-boundary` block, `oriveda check boundaries` reports
every cross-domain dependency the specs don't allow. When the domain's
spec is Frozen, it reports a violation; when the spec is still Draft, it
reports a divergence to log. See `engine/README.md` and
`examples/engine-boundary-check-walkthrough.md`.

---

## Naming Convention

### Specifications

Oriveda's own protocols, one per milestone (see `knowledge/`):

```text
OV-000 Knowledge Acquisition Specification (M1)
OV-001 M1 Discovery Protocol
OV-002 M2 Constitution Protocol
OV-003 M3 System Architecture Protocol
OV-004 M3 Technology Decisions Protocol
OV-005 M4 Standards Protocol
OV-006 M5 Domain Specification Protocol
OV-007 M6 Feature Specification Protocol
OV-008 M7 Prompt Library Protocol
```

---

### Architecture Decision Records

```text
ADR-0001
ADR-0002
ADR-0003
ADR-0004
ADR-0005
ADR-0006
ADR-0007
ADR-0008
ADR-0009
```

---

### Project documents

A target project's own Discovery, Constitution and Architecture documents
(`ADR-0004`):

```text
DISC-RECOMMENDATIONS
CONST-CORE
ARCH-SYSTEM
```

---

### Domains

```text
DOM-CATALOG
DOM-INVENTORY
DOM-ORDER
DOM-PAYMENT
```

---

### Features

```text
FEAT-WISHLIST
FEAT-COUPONS
FEAT-CHECKOUT
```

---

### Standards

```text
STD-API
STD-DATABASE
STD-CODE
STD-TESTING
```

---

### Prompt Templates

The fixed catalog defined by `OV-008`, one per protocol above plus one
cross-cutting review prompt, in `knowledge/prompts/`:

```text
PRM-DISCOVERY
PRM-CONSTITUTION
PRM-ARCHITECTURE
PRM-STANDARDS
PRM-DOMAIN
PRM-FEATURE
PRM-REVIEW
```

---

## Metadata Specification

Every specification begins with machine-readable metadata.

```yaml
---
id: OV-001
title:
version:
status:
owner:
reviewers:
created:
updated:
milestone:
category:
priority:
depends_on:
required_by:
related_documents:
related_domains:
related_features:
related_decisions:
tags:
risk:
complexity:
---
```

This metadata allows future tooling and AI agents to understand relationships between specifications without parsing natural language.

---

## Specification Lifecycle

Every specification follows the same lifecycle.

```text
Proposal
      │
      ▼
Draft
      │
      ▼
Architecture Review
      │
      ▼
Revision
      │
      ▼
Approved
      │
      ▼
Frozen
      │
      ▼
Superseded
```

Knowledge evolves deliberately.

**Freeze on proof, not on paper (`ADR-0005`).** How much rigor a
specification needs, and when it must be Frozen, depends on its `risk`
field:

| Tier | Must be Frozen before… |
| --- | --- |
| High: the Constitution, domain boundaries, data ownership, auth, payments, decisions costly to reverse | …implementation of anything that touches it |
| Medium: most domain and feature specs, Standards | …the first release that ships what it governs |
| Low: routine features (a short *spec card*, `templates/spec-card-template.md`) | …the first release that ships it |

Work may start on specs that are still Draft, as long as the claims it
relies on are at ≥60% confidence and owner-acknowledged. Disagreements
between code and Draft specs go in the target project's divergence log
(`templates/divergence-log-template.md`). A spec with open divergences
cannot be Frozen.

---

## Versioning

Oriveda maintains two independent version histories.

### Framework Version

Tracks the evolution of Oriveda itself.

Example:

```text
0.1.0
0.2.0
1.0.0
```

---

### Specification Version

Tracks revisions to individual specifications.

Example:

```text
OV-001 v1.0.0
OV-001 v1.1.0
OV-001 v2.0.0
```

---

## Contribution Guidelines

Every contribution should improve both the implementation **and** the engineering knowledge.

### Rules

1. Every specification must include metadata.
2. Every architectural decision must have an ADR.
3. Every feature belongs to exactly one owning domain.
4. Every specification declares its dependencies.
5. Breaking changes require impact analysis.
6. No orphan specifications.
7. Documentation and implementation evolve together.
8. Cross-references must remain valid.
9. New standards should be reusable beyond a single project.
10. Engineering knowledge is treated as a first-class artifact.

---

## Long-Term Vision

Oriveda is intentionally domain-agnostic — nothing in the framework itself is tied to any one product, industry, or tech stack.

The long-term goal is to make Oriveda reusable for any software system — from SaaS platforms and marketplaces to healthcare, ERP, fintech, and AI-native applications.

Ultimately, Oriveda aims to become an engineering operating system where humans and AI collaborate using shared knowledge instead of isolated prompts.

---

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
