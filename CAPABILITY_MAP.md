# Capability Map — Worshipping Sekhmet Public Document Library

**Document:** `CAPABILITY_MAP.md`
**Status:** Draft
**Classification:** PUBLIC
**Responsible:** Valkyrie in Control of the Valkyrie Joint Command (Service Owner, public interface)
**Date:** 2026-12-17

---

## 1. Purpose

This document maps the **organizational capabilities** required to operate the PUBLIC document library of Worshipping Sekhmet.

It exists because the repository structure — the roles, the teams, the CODEOWNERS — is the *form* of the organization, not its *capability*. A structure without capability is a shell. This document names the capabilities the structure depends on, the framework practices through which they are recognized, and the architectural views against which they are assessed.

**What this document is not.** It is not a compliance certificate, a maturity verdict, or a statement that the capabilities are fully in place. It is a map with honest gaps — marked `[NEEDS_SPECIFICATION]` where a capability is not yet established.

---

## 2. The Two Frames

### 2.1 The ITIL Capability View

ITIL 4 describes organizational capability through **management practices** — the practices through which an organization creates, delivers, and supports services. ITIL 4 is referenced as a maturity model by the SoA Framework (§7.2) and used by the Value Creation Maturity Audit (VJC-VIC-VAS-VCMA-001, PUBLIC).

### 2.2 The SoA Views

The Architecture Framework (VJC-ViC-ARCH-SoA-001) defines **five internally binding architectural views**:

| View | Name | What it binds |
| :--- | :--- | :--- |
| **View 1** | Operational & MHO | MHO gates, override paths, termination paths, decision authority |
| **View 2** | Systems & Service | Service layers, interfaces, data flows |
| **View 3** | Security & Classification | Asset Inventory, classification, caveats |
| **View 4** | Personnel & Competency | W-Level allocation, succession, cross-pillar mobility |
| **View 5** | Strategic & Ma'at | Traceability to Charter, Policy, MHO-Concept |

The SoA Framework is in draft status (accreditation pending, VAS v9.0). Its views are referenced here as the structural standard — its content is not reproduced.

### 2.3 How the two frames compose

- The **SoA Views** answer: *what structure must the architecture have?*
- The **ITIL Capability View** answers: *what must the organization be able to do to operate that structure?*

The capability map is the intersection: for each capability, the practice that names it, the view that binds it, the role that carries it, and the maturity it has reached.

---

## 3. The Capability Map

| Capability | ITIL practice | SoA view | Carrier | Maturity |
| :--- | :--- | :--- | :--- | :--- |
| **Classification Assurance** | Information Security Management | View 3 | Valkyrie in Control of the Valkyrie Joint Command (platform gate); Valkyrie Accreditation Authority (Asset Register origin) | Defined |
| **Document Catalogue Management** | Service Catalogue Management; Configuration Management | View 2 | Valkyrie in Control of the Valkyrie Joint Command | Defined |
| **Role and Competence Management** | Workforce and Talent Management | View 4 | J1 — Personnel, under the accountable Valkyrie in Control of the Valkyrie Joint Command | Defined — partial |
| **Joint Position Coordination** | Relationship Management | View 1 | Valkyrie in Control of the Valkyrie Joint Command (accountable); J1, J3, J6, VHA (contributors) | Defined — not yet demonstrated |
| **Boundary and Traceability Stewardship** | Risk Management; Strategy Management | View 5 | Valkyrie in Control of the Valkyrie Joint Command | Defined |
| **Oversight Capability Assurance** | Risk Management; Service Continuity | View 1 | Valkyrie in Control of the Valkyrie Joint Command; J1 — Personnel | `[NEEDS_SPECIFICATION]` |
| **Change, Review and Improvement** | Change Enablement; Continual Improvement | View 2, View 5 | Valkyrie in Control of the Valkyrie Joint Command | Defined — first cycle pending |

### 3.1 Notes on selected capabilities

**Classification Assurance** — the PUBLIC-only gate, the Downward Compilation discipline, the derivation note, the classification statement in every document. The capability is that the organization can *enforce* the boundary, not only *document* it.

**Joint Position Coordination** — the C4ISR family as a joint position; all-contributors review; escalation to the accountable role. The structure is established; the capability is demonstrated when a real pull request runs through the all-contributors review.

**Oversight Capability Assurance** — the instruments exist (Appendix A: the three patterns, the Layer B KPIs); the operational measurement and capacity assurance do not yet. The capability is `[NEEDS_SPECIFICATION]` until the first capacity-assurance cycle is run.

**Change, Review and Improvement** — the cycles (`MATURATION.md`), the pull-request review, the validation workflow. The cycle structure is documented; the first operational cycle has not yet run.

---

## 4. Maturity

The maturity levels follow ITIL 4 SVS as referenced by the SoA Framework (§7.2) and used by the VCMA:

| Level | Meaning |
| :--- | :--- |
| **Defined** | The practice is documented; its structure exists |
| **Integrated** | The practice interacts with other practices and is demonstrated through operation |
| **Optimised** | The practice improves continuously and adapts |

**Current overall assessment: Defined.** The structure is established; the usage is not yet proven (`MATURATION.md` §6). The transition to *Integrated* is demonstrated through real pull requests, real reviews, real escalations — not through further documentation.

**Target:** the long-term target named in the SoA Framework (§1.3) — maturity at the level of learning from stress and adapting without central intervention.

This assessment is a first pass; it has not been validated by a VCMA cycle.

---

## 5. The J6 Architectural Role — Cross-Pillar

The Valkyrie Joint Command's J6 — Communications, C4ISR (designated in the SoA Framework as the Staff Division for Architecture, C6, Digital Infrastructure) — has an architectural role broader than its document ownership in this repository:

- **Maintaining Authority for the SoA Framework** (VJC-ViC-ARCH-SoA-001 §2). J6 is the lead processing unit and Point of Contact — not the Owner. Ownership lies with the Valkyrie in Control of the Valkyrie Joint Command.
- **Architectural Point of Contact for all SMT integrations** — regardless of the sponsoring Pillar (§2.1). The role is cross-pillar: it is not confined to the Valkyrie Joint Command pillar.

In this repository, J6's document ownership is `pillars/joint-command/c4isr-family/` and `pillars/joint-command/jadc2/`. Its architectural role is broader — it is the architectural Point of Contact for the framework as a whole.

The role is recorded in `ROLES.yaml` under `architectural_role`.

---

## 6. Known Gaps

- **View 3 Asset Inventory.** The SoA Framework requires a complete Asset Inventory — architecture components, data flows, personnel roles with access, external dependencies — covering all assets within scope, including PUBLIC assets. This repository has a role structure, a derivation note, and a classification discipline; it does not yet have a formal Asset Inventory in the SoA sense. `[NEEDS_SPECIFICATION]`
- **W-Level allocation.** View 4 binds the allocation of responsibilities to W-Levels (W1–W5). `ROLES.yaml` names the roles; it does not yet map them to W-Levels. `[NEEDS_SPECIFICATION]`
- **Operational demonstration.** Most capabilities are at *Defined*. The transition to *Integrated* requires demonstration through operation — real pull requests, real reviews, real escalations. This is a gap of operation, not of structure.
- **Oversight Capability Assurance.** The instruments exist (Appendix A); the operational measurement and capacity assurance do not yet. `[NEEDS_SPECIFICATION]`
- **Validation workflow.** The `validate-roles` workflow is referenced but not yet implemented. `[NEEDS_SPECIFICATION]`

---

## 7. Relation to Other Documents

| Document | What it covers |
| :--- | :--- |
| `README.md` | Repository overview and navigation |
| `GOVERNANCE.md` | Role matrix, boundary statements, enforcement |
| `ROLES.yaml` | Machine-readable role structure |
| `CODEOWNERS` | Path-to-role mapping, enforced by GitHub |
| `EDITORIAL_STANDARDS.md` | Terminology, Downward Compilation, specification markers |
| `derivation_notes/hierarchy.md` | Provenance of the PUBLIC hierarchy |
| `MATURATION.md` | The repository as development environment |

---

## 8. Terminology

*Valkyrie in Command* and *Valkyrie in Control* are spelled out in prose. Abbreviations appear only in document IDs and technical identifiers (`EDITORIAL_STANDARDS.md` §1.2).

ITIL 4 is referenced as a maturity model (VCMA; SoA §7.2) — not as a compliance framework. The Worshipping Sekhmet framework remains bound to its own normative documents.

---

> **Learning Note:** A structure names who is responsible. A capability names what the organization can do. Neither is the other.
> Ask: *for the capability I carry, is the structure in place — and is it demonstrated in operation?*

---

*Ma'at weighs. Policy Supremacy holds. Zero Tolerance.*
