# Exploration — A Field Guide to the Repository

**Document:** `EXPLORATION.md`
**Status:** Final
**Classification:** PUBLIC
**Responsible:** Valkyrie in Control of the Valkyrie Joint Command (Service Owner, public interface)
**Date:** 2026-12-17

---

## 1. What This Document Is

`MATURATION.md` says *why* this repository is a development environment.
This document says *how* to walk through it — the reading path, the questions
to ask, the first actions, and what to notice along the way.

It is written for aspirant Valkyries and for vetted Valkyries who are new to
this repository. Read it once; then use it as a map.

---

## 2. Before You Begin

You need a GitHub account. Nothing else — the repository is PUBLIC.

What you will find here is the **form** of the organization: seven sovereign
pillars, a staff structure, boundary statements, a capability map, the
manuscript. What you will not find is the internal track: WS RESTRICTED,
Valkyrie Eyes Only, and WS SECRET material is not here and never will be.

This repository is the public interface of the Global Security Framework.
Its Service Owner is the Valkyrie in Control of the Valkyrie Joint Command.
That is why the repository infrastructure and the GSF belong to the Valkyrie
Joint Command pillar — not because the GSF is a pillar, but because its
Service Owner is a pillar's Control Authority.

---

## 3. The First Path — Reading

Start at the root. Read in this order:

1. **`FOREWORD.md`** — the word of the Valkyrie in Command. It is the
   first thing the repository says, and it is addressed to you.
2. **`README.md`** — what this repository is, how it is structured, how to
   navigate it.
3. **`GOVERNANCE.md`** — the role matrix, the boundary statements, the
   enforcement. This is the heart of the public structure.
4. **`ROLES.yaml`** — the same structure, machine-readable. If you read
   `GOVERNANCE.md` first, this will make sense; if you read it first, you
   will see the shape before the prose.
5. **`CAPABILITY_MAP.md`** — what the organization must be *able to do*,
   not only who is responsible. ITIL practices × SoA views.
6. **`MATURATION.md`** — the repository as a development environment.
7. **`pillars/<your pillar>/`** — the documents of the pillar you are
   drawn to. Each has its own README.

Do not try to read everything. Read the first four, then follow what pulls
you.

---

## 4. The Second Path — Asking

You have Copilot at your disposal in this repository. Use it to *interrogate*
the structure, not only to read it.

**Copilot Chat** (in the browser or in an IDE) reads this repository's
instructions — the terminology convention, the structural facts, the
boundaries — and answers within them. Good first questions:

- *What is the difference between Command and Control in this framework?*
- *What does J6 do, and what is its architectural role?*
- *Which pillar do I belong to if my interest is in the Reality Picture?*
- *What is a `[NEEDS_SPECIFICATION]` marker, and why is it a marker of honesty?*
- *What is the GSF, and why does it sit under the Valkyrie Joint Command?*

**Copilot Spaces** — if a space has been created for the repository, it
bundles the core documents and lets you ask grounded questions. If not, you
can ask the repository's Copilot Chat; it reads the same materials.

Notice what Copilot *cannot* tell you: the thresholds, the caveats, the
operating details. Those belong to the internal track. The assistant works
on what is PUBLIC — and it is instructed not to guess at what is not.

---

## 5. The Third Path — Acting

Reading and asking are the first two paths. The third is doing.

**Open an issue.** Any question about the structure, any gap you notice, any
proposal for a document — an issue is the right place. It is dated, attributed,
searchable, and linked. It becomes part of the record.

**Read a pull request.** Watch one. See who is requested, who reviews, who
approves, who merges. Notice the CODEOWNERS mechanism at work: the most
specific rule wins; where multiple teams are listed, all must approve; where
none is listed, the pillar default applies.

**Open a pull request.** The first one need not be large. A missing
cross-reference, a typo, a clarification. The point is to watch the process:
the CODEOWNER review, the escalation path if reviewers disagree, the merge
that ends it.

**Comment.** On an issue, on a pull request, on a discussion. The conversation
is part of the record. A good question is as valuable as a good answer.

---

## 6. What You Will Find — The Structure at a Glance

**Three levels** — do not conflate them:

| Level | What it is | Where it lives |
| :--- | :--- | :--- |
| Organization | Worshipping Sekhmet — the normative core | `command/` |
| Internal Services | The seven sovereign pillars | `pillars/<pillar>/` |
| Offered Service | Global Security Framework (GSF) | `pillars/joint-command/gsf/` |

**Seven sovereign pillars** — coequal under the Valkyrie in Command. No pillar
commands another. In this repository: `joint-command`, `rune-weaving`,
`health-authority`, `accreditation-authority` are active or partial;
`monetary-authority`, `judicial-authority`, `diplomatic-corps` are
placeholders.

**The Valkyrie Joint Command staff** — J1 Personnel, J3 Operations,
J6 Communications/C4ISR are active. J5 is *upward* — policy belongs to the
Valkyrie in Command. J2, J8, J9 are *sideways* — they belong to a sister
pillar. J4, J7 are open.

**The C4ISR family is a joint position** — J1, J3, J6, and the Valkyrie
Health Authority review together. Disagreement escalates to the Valkyrie in
Control of the Valkyrie Joint Command, not to section seniority.

---

## 7. Questions to Hold in Mind

A few questions that make the structure legible. Hold them while you read:

- *What is the boundary of the role I am looking at — and what lies outside it?*
- *Who is accountable for this, and who is responsible?*
- *Which of the two — accountable or responsible — is single and non-delegable?*
- *What is not claimed here? What is marked as still open?*
- *Am I reading a description, a model, or an interpretation?*
- *Is this established, or is it intended?*

The last two are the Epistemic Triad and the current-versus-target-state
discipline. The first four are the via negativa and the RACI logic. You will
find them in every document here.

---

## 8. Exercises

**Exercise 1 — Find the limit.** Open `GOVERNANCE.md` §7 (Boundary Statements).
For each row, ask: *why is this function located where it is?* Then check
`ROLES.yaml` `boundaries` — the same statement, machine-readable.

**Exercise 2 — Read a joint position.** Open the C4ISR family. Notice which
teams review it (four). Find where the escalation path is stated. Then read
A.5 (Synthesis) and ask: *which pattern does the family carry?*

**Exercise 3 — Trace an argument.** Open Chapter 4 §4.2 in the manuscript.
Follow the chain: systemic risk → governance necessity → ZTCE function →
refusal → antifragility → MHO gates. Then open A.6 (Anchoring) and find
where each step is anchored in public sources.

**Exercise 4 — Ask Copilot.** Pick one question from §4 and ask it. Then
verify the answer against the document it cites. If Copilot was wrong,
open an issue.

**Exercise 5 — Open a pull request.** Find something small that can be
improved — a cross-reference, a typo, a clarifying sentence. Open the PR.
Watch the review.

---

## 9. What This Repository Is Not

- **Not the internal track.** WS RESTRICTED, Valkyrie Eyes Only, and WS
  SECRET material is not here. The boundaries are real and are enforced.
- **Not a finished structure.** The status values are honest: active,
  partial, placeholder. The open items are listed, not hidden.
- **Not a substitute for the manuscript.** The book is the High-Level
  Governance Description; this repository is the document library and the
  working space. Read them together.
- **Not a gate.** There is no test here. The structure matures through the
  Valkyries who examine it — not through those who pass something.

---

## 10. Where to Ask

Questions, observations, gaps — an issue is the right place.

If an issue is not the right form: the primary Point of Contact for external
parties is the Valkyrie Joint Command (VHA-DPC-001-PUB §9).

---

> **Learning Note:** A structure becomes real when someone walks through it.
> Ask: *what did I find that I did not expect — and what does that tell me
> about the boundary I have not yet seen?*

---

*Ma'at weighs. Policy Supremacy holds. Zero Tolerance.*
