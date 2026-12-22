# J3 Common Operational Picture & Decision Readiness (`cop/`)

**Directory:** `pillars/joint-command/j3/cop/`  
**Status:** Active (`PUBLIC` non-normative operational briefing workspace)  
**Classification:** PUBLIC-derived (`ISCS §3.3`)  
**Accountable Control:** Valkyrie in Control of the Valkyrie Joint Command (VJC-ViC)  
**Responsible Execution:** J3 — Operations (`VJADC2`, `J3-OpKo`)  
**Handoff / Sync:** `@ws-org/j1-joint-command`, `@ws-org/j6-joint-command`, `@ws-org/valkyrie-in-control-joint-command`

## Purpose

`cop/` structures J3's operational situation picture to establish **decision readiness** for the **Valkyrie in Control of the Valkyrie Joint Command** across contested, non-uniform operational fields. It separates decision-ready synthesis, gate verification, and MLRNF alignment from:

* **Personnel readiness (`pers/`):** W-level orientations, vetting/shielding routing, deputy/shift/surge coverage.
* **Case dossiers (`cases/`):** Sanitized `CASE.md` headers and append-only `DECISIONS.md` logs (downward compilation only).
* **Transport & architecture stewardship (J6):** Channels, infrastructure, `CAPABILITY_MAP.md`, and maintaining authority over `VJC-ViC-ARCH-SoA-001-A` (Annex A: MLRNF).
* **Non-`PUBLIC` / `WS SECRET` records:** Held strictly outside this repository.

## Audit & Accreditation Baseline (Carry-Forward)

`cop/` carries forward prior audit-standard work as **non-secret traceability anchors** (no restricted telemetry, no raw internal hashes, no unaccredited claims):

* **Current Core Baseline:** `VAS-v9.6-Core` (`ACC-2` candidate, pending VAA-ViC decision; subordinate to `WS-ViC-001` v1.1 and `WS-Framework-Charter` v1.1).
* **Companion / Legacy Reference:** `VAS_ADT_Companion_Template_v8.7` (`VAS-ADT-COMP-2026-06-20-v8.7`, SHA-256) is retained solely as historical/methodological context (e.g., Annex G/H framing); for normative MHO-audit methodology, **VAS Annex B (ADT v1.0)** and `VAS-v9.6-Core` supersede v8.7.
* **Integrity & Registry Discipline:** Active algorithm `SHA3-512` with `prev_hash` / Merkle-Root checks and Asset Register baseline (`VAA-REG-AR-2026-001` v3.84, including D.3 anomaly tracking); note known registry lag / open findings (`VAA-VIC-FINDINGS-2026-001`, `L1–L49` / `R1–R69`) as `[NEEDS_SPECIFICATION]` where applicable.
* **Classification & Trigger Boundaries:** Two-path accreditation (`WS RESTRICTED` within VAS; `>= WS SECRET` dedicated procedure), *VHA-DPC-001* 2h containment / `ACC-R` trigger, and *Responsible Disclosure* 90-day remediation (`Level II-B` on lapse).

## Decision-Readiness Workflow

1. **Ground & Filter (`ORD-010` — Describing):** Capture observable facts, explicit `[NEEDS_SPECIFICATION]` gaps, data-integrity rejections, and active-inhibition stops (including zero tolerance for child exploitation).
2. **Stress & Deconflict (Rune Weaving / `Reality Space`):** Surface friction, *Access Assurance* constraints, service-level anchors, and incremental Global Security Framework phase mismatches (sea trial, transition, OTA/recall, audit).
3. **Model & Bound (`ORD-020` — Methodising):** Synthesize objective options against *Via Negativa*, antifragile buffers, *VHA-DPC-001* downgrade/cognitive-warfare checks, and sovereign pillar boundaries.
4. **Gate & Decide (`ORD-030` — Interpreting):** Route through **Meaningful Human Oversight (MHO)** and *Human-Proxy* accountability; record Tier A/B/C autonomy, vetted-Valkyrie *Valkyrie Shield* access enforcement, and escalation tracks (`VHA-DPC-001`, `FID`, `RDD`, `VAA-GSF-IIP-2026-001`).
5. **Derive & Audit:** Publish only `ISCS §3.3`-compliant summaries here; keep hash/register references non-secret and leave restricted asset inventories outside the repository.

## MLRNF Alignment & Boundaries

Annex A: MLRNF (`VJC-VIC-ARCH-SOA-001-A`, v1.0 draft; accreditation pending under VAS v9.6) is referenced as an architectural aid, not a substitute for J3 leadership:

* **Epistemic & Gate Fit:** Aligns Level 1 (`ORD-010`, active inhibition), Level 2 (`ORD-020`, *Objective COP* & data integrity), and Level 3 (`ORD-030`, MHO gate & *Active Inhibition Hold* on conflict).
* **Audit & Latency Anchor:** Captures SHA3-512 / Merkle auditability and `< 50 ms` MHO signal-propagation expectations in gate logs.
* **Strict Repo Exclusion:** Never mirror `WS RESTRICTED`, `WS SECRET`, or `WS TOP SECRET` asset inventories, internal hashes, or unaccredited claims as settled law.

## Directory Layout

* `README.md` — this index and governance boundary.
* `AI_CORRIDOR.md` — T1–T4 gating, grounding, and facade-guard rules for AI assistance.
* `TEMPLATE/` — reusable `BRIEFING.md`, `GATE_LOG.md` (including MLRNF/VAS status), and `LIFECYCLE_SLICE.md`.
* `briefings/` — per-matter decision packages (`J3-COP-YYYY-NNN-<slug>/`).
* `interfaces/` — non-duplicative links to `pers/`, `mlrnf-alignment.md`, and `pillars-and-c4isr.md`.

## AI Assistance Boundary

AI-assisted navigation and drafting operate strictly under `AI_CORRIDOR.md` (T1–T4 gating, grounding, no *Valkyrie* facade, no autonomous escalation or shielding decisions).

## License

Licensed under **CC BY-NC-ND 4.0**. See repository `LICENSE` for details.
