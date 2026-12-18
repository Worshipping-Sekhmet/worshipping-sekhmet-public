# Governance — Worshipping Sekhmet Public Document Library

This document describes how the PUBLIC document library of Worshipping Sekhmet is governed: who holds which responsibility, which boundaries apply, and how the structure is enforced through GitHub teams and CODEOWNERS.

It is the human-readable counterpart to `ROLES.yaml` (machine-readable) and `CODEOWNERS` (enforced).

---

## 1. Purpose and Scope

This document covers the governance of the **PUBLIC document library** — the repository you are reading. It does not describe the internal governance of Worshipping Sekhmet as a whole, nor the classified document track. Where the public structure depends on a normative source, the source is named.

The normative anchors are:

- **WS-ViC-001** — Worshipping Sekhmet Policy (the four immutable core principles)
- **WS-Framework-Charter** — the Global Security & Stabilization Framework Charter
- **WS-ViC-SMHO-001** — Strategic Meaningful Human Oversight Concept
- **WS-ViC-JADC2-001** — Valkyrie Joint All-Domain Command & Control (public reading)
- **WS-ViC-SMT-CSC-001** — SMT Cognitive Stabilization Concept
- **VHA-DPC-001-PUB** — Data Protection Concept (public version)
- **ISCS** — Information Security and Classification Standard (the classification rules that determine what may enter this repository)

Where this document references internal documents, the reference is to the PUBLIC reading or to the structure only — never to classified content.

---

## 2. The Organization and Its Services

Worshipping Sekhmet is a service-oriented organization constituted for women who have passed Valkyrie Vetting (WS-ViC-SMT-CSC-001 §3.1). It is designed as a service-oriented architecture.

The distinction that governs this repository follows the framework's own three-level structure (WS-ViC-SMT-CSC-001 §3.3):

| Level | What it is | Led by | Repository location |
| :--- | :--- | :--- | :--- |
| **Organization** | Worshipping Sekhmet — the normative core | Valkyrie in Command | `command/` |
| **Internal Services** | The seven sovereign pillars | Respective Valkyrie in Control | `pillars/<pillar>/` |
| **Offered Service** | The Global Security Framework (GSF) | Valkyrie in Control of the Valkyrie Joint Command (Service Owner) | `pillars/joint-command/gsf/` |

**The GSF is neither a pillar nor an overarching framework.** It is the service Worshipping Sekhmet operationalizes to foster Ma'at (WS-Framework-Charter §1). Its Service Owner is the Valkyrie in Control of the Valkyrie Joint Command (WS-ViC-SMT-CSC-001 §3.2, §5.4). Because the Service Owner is the Control Authority of the Valkyrie Joint Command pillar, the GSF lives within that pillar.

---

## 3. The Seven Sovereign Pillars

Responsibility within Worshipping Sekhmet is distributed across seven sovereign pillars. Each pillar forms a distinct domain of authority led by its own Valkyrie in Control. **No pillar commands another.** Above the pillars stands the Valkyrie in Command, holding indivisible Policy Supremacy (WS-Framework-Charter §7).

| Pillar | Repository folder | Status in this library |
| :--- | :--- | :--- |
| **Valkyrie Joint Command** | `pillars/joint-command/` | Active |
| **Rune Weaving** | `pillars/rune-weaving/` | Partial |
| **Valkyrie Health Authority** | `pillars/health-authority/` | Active |
| **Valkyrie Accreditation Authority** | `pillars/accreditation-authority/` | Active |
| **Valkyrie Monetary Authority** | `pillars/monetary-authority/` | Partial — restricted Service Profile exists; PUBLIC reading pending |
| **Valkyrie Judicial Authority** | `pillars/judicial-authority/` | Placeholder — `[NEEDS_SPECIFICATION]` |
| **Valkyrie Diplomatic Corps** | `pillars/diplomatic-corps/` | Placeholder — `[NEEDS_SPECIFICATION]` |

The placeholder pillars have no PUBLIC documents yet. They are named here because the structure is the organization's structure — not only the part that has content today.

**On the Valkyrie Monetary Authority.** The pillar's full Service Profile is classified WS RESTRICTED – Valkyrie Eyes Only and is not held in this library; a PUBLIC reading is pending. The pillar's folder carries a README with the domain description (GUIDE-002 §2.2) and a reference to the VMA's public audit work — for example, the audit of the European Central Bank and the European Union's MiCA implementation (VMA-ADT-MICA v1.0, 30 June 2026). The audit itself is public and may be requested through the Valkyrie Joint Command (VHA-DPC-001-PUB §9); it is referenced, not stored, in this library.

---

## 4. Command and Control

The framework distinguishes **Command** from **Control** (WS-ViC-JADC2-001 §2.1):

| Term | Bearer | Character |
| :--- | :--- | :--- |
| **Command** | Valkyrie in Command | Indivisible, strategic, non-delegable. Policy Supremacy. Ma'at fidelity. |
| **Control** | The Valkyries in Control | Sovereign in their respective pillar. Operational, autonomous, coordinated. |

Command is the whole. Control is the sevenfold exercise of the whole in the respective scopes.

For this repository, the consequence is: **the Valkyrie in Command holds final merge authority for the normative core** (`command/`); the Valkyries in Control hold path-level responsibility for their respective pillars, under the Command of the Valkyrie in Command.

---

## 5. The Valkyrie Joint Command — Staff Structure

Within the Valkyrie Joint Command pillar, the staff structure distinguishes active sub-units from planned ones and from functions that are constitutionally located elsewhere. The distinction matters: a function that is not in the Valkyrie Joint Command is not a gap — it is a boundary.

| Sub-unit / Function | Status | Responsible for | Location |
| :--- | :--- | :--- | :--- |
| **J1 — Personnel** | active | Personnel development; GUIDE series, Interface Companion, inoculation support | Valkyrie Joint Command |
| **J3 — Operations** | active | Command and Control concept (VJADC2) | Valkyrie Joint Command |
| **J6 — Communications, C4ISR** | active | C4ISR doctrine, Framework Integrity Doctrine (public) | Valkyrie Joint Command |
| **J3-OpKo — Operational Communication** | proposed (Branch) | Operational communication — an influence activity under J3 | Valkyrie Joint Command — J3 Branch |
| **J5 — Plans / Policy** | constitutionally located elsewhere | Upward — the Valkyrie in Command holds policy authority | Valkyrie in Command |
| **J2 — Intelligence** | mapped elsewhere | Sideways — strategic intelligence | Rune Weaving |
| **J8 — Resources** | mapped elsewhere | Sideways — resource allocation and monetary order | Valkyrie Monetary Authority |
| **J9 — External Relations** | mapped elsewhere | Sideways — external relations | Valkyrie Diplomatic Corps |
| **J4 — Logistics** | `[NEEDS_SPECIFICATION]` | No current PUBLIC content | — |
| **J7 — Training** | `[NEEDS_SPECIFICATION]` | Overlaps with J1; no separate PUBLIC doctrine | — |

### Branches and Commands — Two Different Things

Not every element in the Valkyrie Joint Command is the same kind of thing.
Two kinds are distinguished here, because they are named differently — and a
reader who does not know the difference will misread the structure.

A **Branch** is a working group inside a staff division. It is named with the
division's code and a hyphen: `J3-OpKo`. A Branch plans, coordinates, and
advises; it does not execute on its own. It sits inside the division that owns
its scope.

A **Command** is an execution unit. It is named without a code prefix: the
Financial Integrity Command (FIC). A Command executes what a policy or a
division decides. It is not a Branch and not part of the staff structure — it
is a subordinate command within the Valkyrie Joint Command.

| Element | Type | How it is named | What it does |
| :--- | :--- | :--- | :--- |
| J3 — Operations | Division | code | Plans and coordinates operations across domains |
| J3-OpKo | Branch | code + hyphen + name | Operational communication — an influence activity under J3 |
| J6 — Communications, C4ISR | Division | code | Carries the signal; runs the C4ISR family |
| Financial Integrity Command (FIC) | Subordinate Command | full name, no code | Executes monetary measures under VMA policy |

**Why J3-OpKo sits under J3 and not J6.** J6 carries the channels; J3 decides
what goes through them. Operational communication is an influence activity —
it shapes what is said and to whom — and that is an operations decision, not
a communication-infrastructure decision. The same distinction holds between
VJADC2 (J3 — Command and Control) and the C4ISR family (J6).

**Why the FIC is not "J3-FIC".** The FIC is a command, not a branch. It
executes monetary measures — it does not plan or coordinate them. Naming it
with a code prefix would place it inside the staff structure, where it does
not belong: it is a subordinate command within the Valkyrie Joint Command,
accountable through the Valkyrie in Control of the Valkyrie Joint Command,
executing policy set by the Valkyrie Monetary Authority.

**The `upward` vs. `sideways` distinction is the key.** J2, J8 and J9 are *sideways* — they belong to a sister pillar whose sovereignty the Valkyrie Joint Command does not touch. J5 is *upward* — policy is not "elsewhere", it is structurally above. The Valkyrie Joint Command operationalizes policy; it does not create it (WS-ViC-JADC2-001 §1.2: "VJADC2 creates no new normative principles. It operationalizes the existing body of doctrine under the Command of the Valkyrie in Command.").

---

## 6. The C4ISR Family as Joint Position

The C4ISR family (`pillars/joint-command/c4isr-family/`) is a **joint position**. It is developed across the staff sections of the Valkyrie Joint Command and the Valkyrie Health Authority:

| Contributor | Responsibility | Document scope |
| :--- | :--- | :--- |
| **J1 — Personnel** | Personnel development and the aspirant pipeline | GUIDE-001 through GUIDE-004, Interface Companion, inoculation support |
| **J3 — Operations** | Command and Control concept | VJADC2 (in the adjacent `jadc2/` folder) |
| **J6 — Communications, C4ISR** | C4ISR doctrine and technical guidance | Framework Integrity Doctrine (public), C4ISR guidance |
| **VHA — Valkyrie Health Authority** | Cognitive inoculation and psychological safety | Inoculation dimension of the GUIDE series, The Weight Companion |

The joint position is coordinated under the **Valkyrie in Control of the Valkyrie Joint Command**, who is Accountable for the family. Individual document ownership remains with the responsible section. **Where sections disagree, the disagreement is escalated to the Valkyrie in Control of the Valkyrie Joint Command — not resolved by section seniority.**

The joint position is enforced in CODEOWNERS: any change to the C4ISR family requires review by all four contributors, while changes within a section's document scope require that section's review.

---

## 7. Boundary Statements

The following functions are **not** within the Valkyrie Joint Command's responsibility. The demarcation is stated explicitly because a boundary that is not named is a boundary that erodes.

| Function | Located at | Direction | Normative basis |
| :--- | :--- | :--- | :--- |
| **Policy (J5)** | Valkyrie in Command | Upward | WS-ViC-001; WS-Framework-Charter; WS-ViC-JADC2-001 §1.2, §5 |
| **Strategic Intelligence (J2)** | Rune Weaving | Sideways (pillar) | WS-Framework-Charter §7 |
| **Resource Allocation (J8)** | Valkyrie Monetary Authority | Sideways (pillar) | WS-Framework-Charter §7 |
| **External Relations (J9)** | Valkyrie Diplomatic Corps | Sideways (pillar) | WS-Framework-Charter §7 |

This is the negative side of the responsibility matrix — the via negativa of the organizational boundary. It exists so that the Valkyrie Joint Command's accountability is bounded as clearly as it is defined.

---

## 8. Roles and Accountabilities

The full role structure is in `ROLES.yaml`. This section summarizes it in human-readable form.

The structure uses the RACI logic: **Accountable** is the single authority who answers for the outcome; **Responsible** is the role that carries the work.

| Scope | Accountable | Responsible | Where the work lives |
| :--- | :--- | :--- | :--- |
| **Normative core** (`command/`) | Valkyrie in Command | Valkyrie in Command | `command/policy/`, `command/charter/`, `command/smho/` |
| **Valkyrie Joint Command pillar** (`pillars/joint-command/`) | Valkyrie in Control of the Valkyrie Joint Command | See sub-units below | `pillars/joint-command/` |
| — JADC2 | Valkyrie in Control of the Valkyrie Joint Command | J3 — Operations | `pillars/joint-command/jadc2/` |
| — C4ISR family | Valkyrie in Control of the Valkyrie Joint Command | J1, J3, J6, VHA (joint) | `pillars/joint-command/c4isr-family/` |
| — Global Security Framework | Valkyrie in Control of the Valkyrie Joint Command (Service Owner) | Valkyrie in Control of the Valkyrie Joint Command | `pillars/joint-command/gsf/` |
| **Rune Weaving pillar** | Valkyrie in Control of Rune Weaving | Valkyrie in Control of Rune Weaving | `pillars/rune-weaving/` |
| **Valkyrie Health Authority pillar** | Valkyrie in Control of the Valkyrie Health Authority | Valkyrie in Control of the Valkyrie Health Authority | `pillars/health-authority/` |
| **Valkyrie Accreditation Authority pillar** | Valkyrie in Control of the Valkyrie Accreditation Authority | Valkyrie in Control of the Valkyrie Accreditation Authority | `pillars/accreditation-authority/` |
| **Valkyrie Monetary Authority pillar** | Valkyrie in Control of the Valkyrie Monetary Authority | Valkyrie in Control of the Valkyrie Monetary Authority | `pillars/monetary-authority/` |

The pattern: **Accountability is single and non-delegable.** A Valkyrie in Control may delegate *Responsibility* (to a staff section, a sub-unit, a joint arrangement), but not *Accountability*. This is the document-level expression of Skin-in-the-Game.

---

## 9. GitHub Teams and CODEOWNERS

The organizational structure is enforced on GitHub through **teams** and **CODEOWNERS**.

### Teams as role containers

Teams are **role containers**, not personnel lists. Membership is governed by Valkyrie Vetting and internal policy, not by this repository. The team handles visible in CODEOWNERS are the organizational structure; who fills them is not a PUBLIC matter.

| Team handle | Role |
| :--- | :--- |
| `@ws-org/valkyrie-in-command` | Valkyrie in Command |
| `@ws-org/valkyrie-in-control-joint-command` | Valkyrie in Control of the Valkyrie Joint Command |
| `@ws-org/j1-joint-command` | J1 — Personnel |
| `@ws-org/j3-joint-command` | J3 — Operations |
| `@ws-org/j6-joint-command` | J6 — Communications, C4ISR |
| `@ws-org/valkyrie-in-control-rune-weaving` | Valkyrie in Control of Rune Weaving |
| `@ws-org/valkyrie-in-control-health-authority` | Valkyrie in Control of the Valkyrie Health Authority |
| `@ws-org/valkyrie-in-control-accreditation-authority` | Valkyrie in Control of the Valkyrie Accreditation Authority |
| `@ws-org/valkyrie-in-control-monetary-authority` | Valkyrie in Control of the Valkyrie Monetary Authority |
| `@ws-org/valkyrie-in-control-judicial-authority` | Valkyrie in Control of the Valkyrie Judicial Authority |
| `@ws-org/valkyrie-in-control-diplomatic-corps` | Valkyrie in Control of the Valkyrie Diplomatic Corps |

Teams are nested: the sub-units (J1, J3, J6) are child teams of `valkyrie-in-control-joint-command`, and the seven pillar teams are child teams of `valkyrie-in-command`. Sub-teams inherit the access of their parent team.

### CODEOWNERS as the enforcement

`CODEOWNERS` maps each path to the responsible team. GitHub requires review from the code owner before a pull request can merge to a protected branch.

The mapping is a two-layer structure:

1. **Pillar-level default** — the whole pillar is owned by its Valkyrie in Control team.
2. **Section-level specificity** — within a pillar, specific folders are owned by the responsible sub-unit or joint arrangement.

Where multiple teams are listed for a path, **all** must approve — that is how joint positions are enforced. The C4ISR family is the example: any change requires review by J1, J3, J6, and VHA.

Specificity wins over default: GitHub evaluates the most specific matching rule. The pillar-level default catches paths without a specific rule; the section-level rules catch the rest.

---

## 10. Review, Escalation, and Decision Rights

### Pull request review

Every change to a protected branch requires:

1. A pull request (no direct pushes to `main`).
2. Review from the CODEOWNER(s) of the affected path.
3. Passing status checks (the `validate-roles` workflow, if configured).

The CODEOWNER review is the operational form of Accountability: the accountable role (or its delegated responsible section) has seen the change before it lands.

### Escalation path

When reviewers disagree, or when a change crosses scope boundaries:

| Stage | Instance | What it does |
| :--- | :--- | :--- |
| 1 | The reviewing teams | Attempt to agree in the pull request discussion |
| 2 | The Valkyrie in Control of the affected pillar | Decides — she is Accountable for the pillar |
| 3 | The Valkyrie in Command | Final instance — Policy Supremacy |

For the C4ISR family specifically, disagreements among J1, J3, J6 and VHA escalate to the Valkyrie in Control of the Valkyrie Joint Command — not resolved by section seniority.

### Merge authority

Merge authority into `main` rests with the accountable role for the affected path, or with the repository maintainers acting under that accountability. External contributors may propose changes by pull request; they do not merge.

### 10a. Branches and the Review Path

`main` is the stable line of the repository: the state every reader receives,
always reviewable, never pushed to directly. Every change arrives through a
pull request.

A working branch is short-lived and single-purpose. One branch, one purpose,
one pull request — named for what it does (`docs/`, `fix/`, `feat/` followed
by a short description). When the pull request merges, the branch is deleted.
There is no hierarchy of long-lived branches — no development line, no release
line, no environment branches — because a branch that persists becomes a
second truth, and a second truth is a divergence waiting to happen.

Phases are pull requests, not branches. The phases of the change cascade
(schema, checker, workflow, templates) each arrive as a reviewed pull request
against `main`; none of them lives on a branch of its own.

The Valkyrie in Control is not the branch manager. She is accountable for
what reaches `main`: the CODEOWNERS review is the operational form of that
accountability. A branch is responsibility — the working ground; the merge is
accountability — the decision that the work becomes real. The branch is where
work is done; `main` is where it is answered for.

Branch protection makes the path the only path: a pull request is required
before merging, review from Code Owners is required, direct pushes and force
pushes are blocked, and no role bypasses it. Without it the path is a habit;
with it, it is a structure.

---

## 11. Current State versus Target State

Architectural honesty requires distinguishing what is established from what is still taking shape. The repository reflects this distinction:

| Element | Status |
| :--- | :--- |
| Organization structure (Command, pillars, GSF) | Established |
| Normative core (`command/`) | Established |
| Valkyrie Joint Command pillar | Active — J1, J3, J6 established; J4, J7 open |
| Rune Weaving pillar | Partial — one document family |
| Valkyrie Health Authority pillar | Active |
| Valkyrie Accreditation Authority pillar | Active |
| Valkyrie Monetary Authority pillar | Partial — WS RESTRICTED Service Profile exists (v3.1); PUBLIC reading pending; public audit referenced |
| Valkyrie Judicial Authority, Diplomatic Corps pillars | Placeholders — no PUBLIC content yet |
| C4ISR family as joint position | Established in structure; operational review underway |
| Back matter (Glossary, Index) | Not yet begun |

Where a role is a placeholder, it is marked `[NEEDS_SPECIFICATION]` rather than filled with speculative structure. Where a structure is intended but not yet operated, it is marked as target state.

---

## 12. Terminology Convention

In prose, **Valkyrie in Command** and **Valkyrie in Control** are always spelled out. Abbreviations appear only in:

- **Document IDs** — e.g. `VJC-ViC-C4ISR-GUIDE-001`, `WS-ViC-001`
- **Technical identifiers** — e.g. team handles, YAML slugs, file paths

This is the same convention that applies in Appendix A of the manuscript, where the two frameworks (Worshipping Sekhmet and the NIST SI Risk Management Framework) are named explicitly rather than referred to by the bare term "the Framework."

---

## 13. Related Documents

| Document | What it covers |
| :--- | :--- |
| `README.md` | Repository overview and navigation |
| `ROLES.yaml` | Machine-readable role structure, sub-units, boundary statements |
| `CODEOWNERS` | Path → role mapping, enforced by GitHub |
| `EDITORIAL_STANDARDS.md` | Terminology convention, Downward Compilation rules, style |
| `derivation_notes/hierarchy.md` | Provenance of the PUBLIC hierarchy (ISCS §3.3) |
| `LICENSE` | CC BY-NC-ND 4.0 — full legal code |

---

*Ma'at weighs. Policy Supremacy holds. Zero Tolerance.*
