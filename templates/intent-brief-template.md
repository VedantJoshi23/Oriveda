---
id: INTENT-BRIEF
title: "<Project Name> — Intent Brief"
version: 0.1.0
status: Draft
owner:
reviewers: []
created:
updated:
milestone: M1
category: Discovery
priority: High
depends_on: []
required_by: []
related_documents: []
related_domains: []
related_features: []
related_decisions:
  - ADR-0008
tags:
  - delegation
risk: High
complexity: Low
---

# Intent Brief

Save this file as `knowledge/discovery/INTENT-BRIEF.md`. It is needed only
if the project uses delegated review (`ADR-0008`).

It tells the agents that answer for the owner what the owner wants. An agent
may draft it, but only the owner approves or changes it. Show the owner the
full text, not a summary. On approval, set `status: Approved` and add the
owner to `reviewers`. Each later change needs the owner's approval, raises
the version and gets a row in the delegation log.

Mark every line the owner didn't say themselves with "(proposed by the
agent)", so that they can see what they are approving. Keep the brief to
about a page.

**Applies to:** <the whole project, or named slices>

## Goals

What this is for, and what success looks like.

## Where the Idea Came From

Any guide, document, example or product behind it. Read each one before the
owner approves the brief. Write "none" if there is none.

## What the Owner Can Judge

- **Has direct experience of:**
- **Can judge:**
- **Prefers to leave to a recommendation:**

## Priorities, in Order

Which goal wins when two conflict.

1.
2.

## Must Hold

Non-negotiables.

-

## Not Wanted

-

## Ask Me If…

Triggers that always go to the owner, on top of the decisions `ADR-0008`
rule 3 reserves.

-
