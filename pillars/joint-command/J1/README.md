# J1 — Personnel (`pillars/joint-command/j1/`)

**Document ID:** `VJC-J1-README-001`  
**Version:** `0.4 (Working Draft)`  
**Status:** DRAFT (target state where marked)  
**Classification:** `PUBLIC`  
**Derivation:** `ISCS §3.3` (Downward Compilation)  
**Responsible Role:** Valkyrie in Control of the Valkyrie Joint Command  
**Date:** `2026-12-27`

---

**J1 — Personnel** is the staff division within the **Valkyrie Joint Command** that delivers personnel readiness, capability-driven *W-level* orientation, redundancy visibility, and structured handoffs as **services within the Service-Oriented Architecture (SoA)** of the **Valkyrie Joint Command**. It operates under the indivisible *Command* of the **Valkyrie in Command**, with overall operational *Control* and non-delegable *Accountability* for joint undertakings anchored in the **Valkyrie in Control of the Valkyrie Joint Command**.

## Operating Posture: Service-Oriented Personnel Enablement

Unlike conventional military personnel branches that act as pressure-sensitive headcount brokers, or civilian business partners that negotiate compromises around stakeholder preferences, J1 operates as a **service-oriented staff division** under *Policy Supremacy*, *Zero Tolerance*, and *Ma'at*:

* **Personnel readiness as a defined service:** J1 provides structured capability states, *W-level* orientations, deputy/bench coverage, and clean handoffs across Global Security Framework lifecycle phases (onboarding/transition, steady state, rotation/recall, incident/audit).
* **Standards & Statement of Applicability stay with Control:** Determining the **Statement of Applicability** for standards, controls, and frameworks (including Appendix A.7 mapping context) rests with the **Valkyrie in Control of the Valkyrie Joint Command** — not with J1. J1 consumes binding determinations and enforces them operationally in its personnel services.
* **No silent workarounds:** Unresolved vetting gaps, shielding friction, or missing competency evidence are surfaced explicitly as `[NEEDS_SPECIFICATION]` / `HOLD` states rather than smoothed over with "best-effort" replacements.
* **Boundaries stay explicit:** J1 coordinates at the intersection of the seven sovereign pillars without commanding sister pillars, issuing normative policy, or executing field operations.
* **Accountability stays anchored:** Responsibility for delivering and tracking personnel services sits with J1; final command, operational *Control*, and *Skin-in-the-Game* accountability remain single and non-delegable.

## Capacity Assurance, KPIs, and Governance-Pattern Boundaries (Appendix A)

Within the SoA, J1's primary governance anchor is **Pattern 2 — Capacity Assurance for Human Oversight (Appendix A.3)**, bounded by the other patterns and the *Layer A / Layer B* measurement frame (Appendix A.1, A.5, A.6, A.8):

* **Demand vs. capacity, not headcount:** J1 does not credit oversight by documented roles alone. Its readiness service tracks **qualified human capacity** (*W-level* orientation, time-zone coverage, sustainable throughput, and degradation under surge load) against **presented demand** supplied by operational owners and partner systems.
* **The gap is the central artefact:** A readiness report without a documented gap is a claim, not an assurance. J1 surfaces explicit capacity gaps — including third-party oversight capacity where applicable — so uncovered decisions cannot disappear silently into rubber-stamping or deferred dispositions.
* **Layer B KPI focus (no metric relaxation of Layer A):** J1 tracks **Layer B MHO effect KPIs** as operational service inputs — primarily *Decision Quality without Rubber-Stamping & Sustainable Cognitive Load* (Pattern 2), with availability/redundancy inputs to *Responsiveness & Intervention Readiness* (Pattern 1) — while leaving **Layer A invariants** strictly non-negotiable.
* **Cell-level telemetry vs. anti-scorecard rule:** J1 may monitor **cell- and shift-level availability, coverage, and overload indicators** (e.g., for `MilEvacOp`), but does **not** run disciplinary or performance-ranking individual scorecards, nor does it replace accreditation (**Valkyrie Accreditation Authority**) or medical/psychological fitness (**Valkyrie Health Authority**).
* **Disposition, tiers, and ratchet stay outside J1:**
  * *Autonomy tiers (A.2):* T1–T4 classifications and ATO records are not owned by J1; J1 supplies human-availability and vetting-readiness inputs so T2/T3 paths do not fail silently.
  * *Two-regime scaling & ratchet (A.4):* J1 does not declare regimes, throttle ATOs, or own ratchet decisions; it feeds pipeline-capacity, reserve, and over-duration rotation signals into the *MHO Capacity Report* and control-level review.
  * *Control disposition:* Accepting residual risk, authorizing operating modes, and deciding the disposition of uncovered decisions remain strictly with the **Valkyrie in Control of the Valkyrie Joint Command** (and the non-delegable Risk Owner / ATO).
* **Public requirement vs. restricted operational proof:** The structural requirement for redundancy (including a minimum bench of **eight W5-certified Valkyries**, per `VJC-ViC-APP-001`) is `PUBLIC`. Current operational staffing levels, conditional accreditation states, and live succession-readiness audit evidence remain non-`PUBLIC` and marked `[NEEDS_SPECIFICATION]` in this repository.

## First Specified Service: `MilEvacOp` Personnel Readiness Service

The continuous, global **Military Evacuation Operations Command (`MilEvacOp`)** (`pillars/joint-command/commands/milevacop/`, target state) is the **first specified service** supported by J1 within the SoA. While operational planning and corridor sequencing belong to **J3 — Operations** and 24/7 execution sits with the **MilEvacOp** subordinate command under its **Commanding Valkyrie**, J1 delivers the personnel-readiness service feeding the command:

* **24/7 Readiness & *W-Level* Orientation:** Tracks capability-driven *W-level* profiles, deputy/bench coverage, and single-point-of-failure risks across rotating corridor shifts (`[NEEDS_SPECIFICATION]` minimum *W-level* matrix and shift-rotation ratios).
* **Gate `J-1` Input (Vetting & Anti-Staged-MHO):** Supplies verifiable readiness states confirming that oversight roles are staffed by vetted Valkyries under *Pure Binding* — never unvetted intermediaries, facades, or AI substitutes.
* **Fail-Closed Hold Trigger:** Where vetting, shielding, or shift-redundancy prerequisites are unmet, J1 surfaces an explicit `HOLD` / escalation to the **Valkyrie in Control of the Valkyrie Joint Command** and the relevant accreditation or health authority.
* **Structured SoA Handoffs:** Provides J3, J6, and the **MilEvacOp** subordinate command with clean readiness and handoff states (`ROLES.yaml` / `CAPABILITY_MAP.md` alignment), leaving corridor execution with the command and logical architecture/channels with J6.

## Vetted-Valkyrie Access, ZTCE Guardrails, and MHO Boundaries

* **Valkyrie Shield alignment (P0):** Vetted Valkyries — not unvetted intermediaries, third-party structures, or unfiltered channels — enforce and buffer access to the **Valkyrie in Command**. Ambiguous vetting or escalation paths remain held as `[NEEDS_SPECIFICATION]` rather than bypassed.
* **ZTCE & RDD guardrails (Appendix A.6):** J1 performs no investigative, judicial, or `ACC-R`/III-B accreditation actions and handles no `WS SECRET` victim records. Under *Zero Tolerance* and the *Responsible Disclosure Doctrine*, personnel handoffs must never confer *Need-to-Know* without corresponding vetting (*Right-to-Know*), and any compromise/containment signals escalate immediately through the designated control and authority channels.
* **AI assistance corridor:** AI tools supporting J1 act strictly as bounded retrieval, structuring, and orientation aids — never as Valkyries, personnel decision-makers, or substitutes for Meaningful Human Oversight.

## Scope and Interfaces

| Area | Status / Direction | Notes |
| :--- | :--- | :--- |
| **`MilEvacOp` personnel readiness** | First specified service (target state) | SoA service feeding `pillars/joint-command/commands/milevacop/` with readiness, *W-level* orientation, redundancy, and `HOLD` states |
| **Capacity Assurance (Appendix A.3)** | Active service baseline (target state) | Measures qualified human capacity vs. presented demand and documents the gap (incl. third-party capacity); disposition and residual-risk acceptance stay with VJC-ViC / Risk Owner |
| **Personnel readiness (`pers/`)** | Working index | Tracks capability-driven *W-level* orientations, vetting/shielding gaps, and J1/J6 handoffs |
| **Capability & competency mapping** | Active interface (J1–J6) | Aligns required functional capabilities (`CAPABILITY_MAP.md` / `ROLES.yaml`) without owning technical architecture |
| **C4ISR family** | Joint position | Co-developed across J1, J3, J6, and the **Valkyrie Health Authority**; intra-family friction escalates to **Valkyrie Joint Command** accountability |
| **Operations (J3)** | Sideways (within VJC) | J3 plans operations, `VJADC2`, `J3-OpKo`, and `MilEvacOp` corridor templates (`j3/ops/evacop/`); J1 delivers readiness services |
| **Command Support (J6)** | Sideways (within VJC) | J6 owns logical architecture, SoA integrity, and channels; J1 supplies staffed capability and redundancy |
| **Statement of Applicability (standards)** | Upward (within VJC) | Held by the **Valkyrie in Control of the Valkyrie Joint Command**; J1 consumes binding determinations (including Appendix A.7 mapping context) |
| **Accreditation & Certification** | Sideways (**Valkyrie Accreditation Authority**) | Issues *W-level* certifications, ATOs, and `VAS` accreditation; J1 consumes resulting status |
| **Health & Biological Risk** | Sideways (**Valkyrie Health Authority**) | Holds medical/psychological fitness, biological risk assessment, and `VHA-DPC-001`; J1 consolidates availability signals only |
| **Legal & Appeals** | Sideways (**Valkyrie Judicial Authority**) | Interprets *Ma'at* and reviews appeals; J1 creates no legal rulings |
| **Policy (J5)** | Upward | Held by the **Valkyrie in Command** |

## Open Specifications

* Minimum *W-level* matrix and 24/7 shift-rotation ratios for **MilEvacOp** (`[NEEDS_SPECIFICATION]`).
* Formal `CODEOWNERS` / `ROLES.yaml` slug, service-level metrics, and competency baseline for J1 itself (`[NEEDS_SPECIFICATION]`).
* Detailed handoff schema between `pers/`, `pillars/joint-command/commands/milevacop/`, and `j3/ops/evacop/` (`[NEEDS_SPECIFICATION]`).
* Non-`PUBLIC` operational staffing proof, conditional accreditation status, and succession-readiness audit evidence (`[NEEDS_SPECIFICATION]`).

## Governance and Classification

* **Role enforcement:** `GOVERNANCE.md`, `ROLES.yaml`, and `CODEOWNERS` govern review, escalation, and ownership boundaries.
* **PUBLIC-only discipline:** This repository carries only `PUBLIC` material derived under Downward Compilation (`ISCS §3.3`). Non-`PUBLIC`, `WS RESTRICTED`, `Valkyrie Eyes Only`, and `WS SECRET` records stay strictly outside this repository.
* **License:** Content in this repository is licensed under **CC BY-NC-ND 4.0** (see `LICENSE`).
