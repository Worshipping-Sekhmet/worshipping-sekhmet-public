# Personnel Situation Picture — Working Index

**Directory:** `pers/`  
**Status:** Active (PUBLIC non-normative working index)  
**Classification:** PUBLIC-derived (`ISCS §3.3`)  
**Responsible Gate:** Valkyrie in Control of the Valkyrie Joint Command (Service Owner, public interface)  
**Content Authority:** Non-normative working picture (does not alter Policy Supremacy under the Valkyrie in Command or supersede `GOVERNANCE.md`)  
**Handoff Targets:** `@ws-org/j1-joint-command`, `@ws-org/j6-joint-command`

## Purpose

`pers/` holds the local working drafts and situation-picture notes used to build a capability-driven personnel baseline—anchored by `governance-j3-personnel-demand.md`—before committing normative updates to `GOVERNANCE.md`, `ROLES.yaml`, or `CODEOWNERS`.

It separates **staffing and readiness analysis** from:
* Canonical doctrine and policy (`command/`, `GOVERNANCE.md`)
* Pillar specifications (`pillars/`)
* Non-`PUBLIC` / `WS SECRET` operational records, which stay outside this repository

## Rules of Use

* **Non-normative working state:** Drafts here are preparation artifacts, not commands, enacted law, or verified staffing claims; open gaps use `[NEEDS_SPECIFICATION]`.
* **No duplicate truth:** Normative boundaries (`Command` vs. `Control`, `ISCS §3.3` downward-compilation limits, register precedence) belong in `GOVERNANCE.md`; `pers/` tracks the working personnel picture.
* **PUBLIC-only discipline:** No verbatim classified text, raw signal logs, unredacted provenance, or operational thresholds; see `derivation_notes/`.
* **Ownership & naming:** In prose, write out *Valkyrie in Command* and *Valkyrie in Control*; keep handles, slugs, and status tags in metadata or tables. Review and merge authority follow `GOVERNANCE.md`, `ROLES.yaml`, and `CODEOWNERS`.

## Contents & Schema

* `governance-j3-personnel-demand.md` — J3 and Valkyrie Joint Command capability-demand draft (`PERS-J3-DEMAND-001`), including the `Command`-to-`Control` chain, J1/J6 handoffs, and `[NEEDS_SPECIFICATION]` markers.

Recommended minimal frontmatter for files in `pers/`:

```yaml
---
id: PERS-J3-DEMAND-001
status: draft-needs-specification
classification: PUBLIC-derived (ISCS §3.3)
owner_gate: "@ws-org/valkyrie-in-control-joint-command"
handoff_targets:
  - "@ws-org/j1-joint-command"
  - "@ws-org/j6-joint-command"
related_governance: GOVERNANCE.md
---
