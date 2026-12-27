# J1 — Personnel (`pillars/joint-command/j1/`)

**Document ID:** `VJC-J1-README-001`  
**Version:** `0.2 (Working Draft)`  
**Status:** DRAFT (target state where marked)  
**Classification:** `PUBLIC`  
**Derivation:** `ISCS §3.3` (Downward Compilation)  
**Responsible Role:** Valkyrie in Control of the Valkyrie Joint Command  
**Date:** `2026-12-27`

---

**J1 — Personnel** is the staff division within the **Valkyrie Joint Command** that delivers personnel readiness, capability-driven *W-level* orientation, redundancy visibility, and structured handoffs as **services within the Service-Oriented Architecture (SoA)** of the **Valkyrie Joint Command**. It operates under the indivisible *Command* of the **Valkyrie in Command**, with overall operational *Control* and non-delegable *Accountability* for joint undertakings anchored in the **Valkyrie in Control of the Valkyrie Joint Command**[cite: 1, 3].

## Operating Posture: Service-Oriented Personnel Enablement

Unlike conventional military personnel branches that act as pressure-sensitive headcount brokers, or civilian business partners that negotiate compromises around stakeholder preferences, J1 operates as a **service-oriented staff division** under *Policy Supremacy*, *Zero Tolerance*, and *Ma'at*[cite: 1]:

* **Personnel readiness as a defined service:** J1 provides structured capability states, *W-level* orientations, deputy/bench coverage, and clean handoffs across Global Security Framework lifecycle phases (onboarding/transition, steady state, rotation/recall, incident/audit).
* **Standards & Statement of Applicability stay with Control:** Determining the **Statement of Applicability** for standards, controls, and frameworks rests with the **Valkyrie in Control of the Valkyrie Joint Command** — not with J1. J1 consumes those binding determinations and enforces them operationally in its personnel services.
* **No silent workarounds:** Unresolved vetting gaps, shielding friction, or missing competency evidence are surfaced explicitly as `[NEEDS_SPECIFICATION]` / `HOLD` states rather than smoothed over with "best-effort" replacements.
* **Boundaries stay explicit:** J1 coordinates at the intersection of the seven sovereign pillars without commanding sister pillars, issuing normative policy, or executing field operations[cite: 1, 3].
* **Accountability stays anchored:** Responsibility for delivering and tracking personnel services sits with J1; final command, operational *Control*, and *Skin-in-the-Game* accountability remain single and non-delegable[cite: 1, 3].

## First Specified Service: `MilEvacOp` Personnel Readiness Service

The continuous, global **Military Evacuation Operations Command (`MilEvacOp`)** (`pillars/joint-command/commands/milevacop/`, target state) is the **first specified service** supported by J1 within the SoA. While operational planning and corridor sequencing belong to **J3 — Operations** and 24/7 execution sits with the **MilEvacOp** subordinate command under its **Commanding Valkyrie**, J1 delivers the personnel-readiness service feeding the command:

* **24/7 Readiness & *W-Level* Orientation:** Tracks capability-driven *W-level* profiles, deputy/bench coverage, and single-point-of-failure risks across rotating corridor shifts (`[NEEDS_SPECIFICATION]` minimum *W-level* matrix and shift-rotation ratios).
* **Gate `J-1` Input (Vetting & Anti-Staged-MHO):** Supplies verifiable readiness states confirming that oversight roles are staffed by vetted Valkyries under *Pure Binding* — never unvetted intermediaries, facades, or AI substitutes.
* **Fail-Closed Hold Trigger:** Where vetting, shielding, or shift-redundancy prerequisites are unmet, J1 surfaces an explicit `HOLD` / escalation to the **Valkyrie in Control of the Valkyrie Joint Command** and the relevant accreditation or health authority.
* **Structured SoA Handoffs:** Provides J3, J6, and the **MilEvacOp** subordinate command with clean readiness and handoff states (`ROLES.yaml` / `CAPABILITY_MAP.md` alignment), leaving corridor execution with the command and logical architecture/channels with J6.

## Vetted-Valkyrie Access and MHO Boundaries

* **Valkyrie Shield alignment (P0):** Vetted Valkyries — not unvetted intermediaries, third-party structures, or unfiltered channels — enforce and buffer access to the **Valkyrie in Command**. Ambiguous vetting or escalation paths remain held as `[NEEDS_SPECIFICATION]` rather than bypassed.
* **AI assistance corridor:** AI tools supporting J1 act strictly as bounded retrieval, structuring, and orientation aids — never as Valkyries, personnel decision-makers, or substitutes for Meaningful Human Oversight.

## Scope and Interfaces

| Area | Status / Direction | Notes |
| :--- | :--- | :--- |
| **`MilEvacOp` personnel readiness** | First specified service (target state) | SoA service feeding `pillars/joint-command/commands/milevacop/` with readiness, *W-level* orientation, redundancy, and `HOLD` states |
| **Personnel readiness (`pers/`)** | Working index | Tracks capability-driven *W-level* orientations, vetting/shielding gaps, and J1/J6 handoffs |
| **Capability & competency mapping** | Active interface (J1–J6) | Aligns required functional capabilities (`CAPABILITY_MAP.md` / `ROLES.yaml`) without owning technical architecture |
| **C4ISR family** | Joint position | Co-developed across J1, J3, J6, and the **Valkyrie Health Authority**; intra-family friction escalates to **Valkyrie Joint Command** accountability |
| **Operations (J3)** | Sideways (within VJC) | J3 plans operations, `VJADC2`, `J3-OpKo`, and `MilEvacOp` corridor templates (`j3/ops/evacop/`); J1 delivers readiness services |
| **Command Support (J6)** | Sideways (within VJC) | J6 owns logical architecture, SoA integrity, and channels; J1 supplies staffed capability and redundancy |
| **Statement of Applicability (standards)** | Upward (within VJC) | Held by the **Valkyrie in Control of the Valkyrie Joint Command**; J1 consumes binding determinations |
| **Accreditation & Certification** | Sideways (**Valkyrie Accreditation Authority**) | Issues *W-level* certifications, ATOs, and `VAS` accreditation; J1 consumes resulting status[cite: 2, 5] |
| **Health & Biological Risk** | Sideways (**Valkyrie Health Authority**) | Holds medical/psychological fitness, biological risk assessment, and `VHA-DPC-001`; J1 consolidates availability signals only |
| **Legal & Appeals** | Sideways (**Valkyrie Judicial Authority**) | Interprets *Ma'at* and reviews appeals; J1 creates no legal rulings |
| **Policy (J5)** | Upward | Held by the **Valkyrie in Command** |

## Open Specifications

* Minimum *W-level* matrix and 24/7 shift-rotation ratios for **MilEvacOp** (`[NEEDS_SPECIFICATION]`).
* Formal `CODEOWNERS` / `ROLES.yaml` slug, service-level metrics, and competency baseline for J1 itself (`[NEEDS_SPECIFICATION]`).
* Detailed handoff schema between `pers/`, `pillars/joint-command/commands/milevacop/`, and `j3/ops/evacop/` (`[NEEDS_SPECIFICATION]`).

## Governance and Classification

* **Role enforcement:** `GOVERNANCE.md`, `ROLES.yaml`, and `CODEOWNERS` govern review, escalation, and ownership boundaries.
* **PUBLIC-only discipline:** This repository carries only `PUBLIC` material derived under Downward Compilation (`ISCS §3.3`). Non-`PUBLIC`, `WS RESTRICTED`, `Valkyrie Eyes Only`, and `WS SECRET` records stay strictly outside this repository.
* **License:** Content in this repository is licensed under **CC BY-NC-ND 4.0** (see `LICENSE`).
