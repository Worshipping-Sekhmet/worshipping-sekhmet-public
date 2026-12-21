### Issue: Strategic Personnel Demand — J3 Capability & Operational Control Baseline

**Labels:** `governance`, `j3`, `joint-command`, `personnel-demand`, `needs-specification`, `downward-compilation`  
**cc:** `@ws-org/j1-joint-command`, `@ws-org/j6-joint-command`, `@ws-org/valkyrie-in-control-joint-command`

#### Context
Companion issue to the proposed `GOVERNANCE.md` update. Evolves the J6 capability-demand pattern for **J3 — Operations** within the **Valkyrie Joint Command** without treating sanitized `PUBLIC` dossiers (`ISCS §3.3`) as J3's core mandate.

#### Leadership & Command-to-Control Line
- **Valkyrie in Control (Valkyrie Joint Command):** Holds overall operational *Control* across the Joint Command and its staff sections (J1, J3, J6, plus authorized liaisons/pillar contributions) during joint operations or upon order from the **Valkyrie in Command**. *Accountability* remains single and non-delegable.
- **J3 — Operations:** Holds operational *Responsibility* for threat-picture leadership, `VJADC2` execution, `J3-OpKo`, and MHO-gated containment/remediation—distinct from J6 channel/infrastructure and `CAPABILITY_MAP.md` stewardship.

#### Required Capabilities (Before Headcount)
1. **Threat-Picture & Engagement Lead (`VJADC2`):** Cross-domain engagement planning, *Access Assurance*, and escalation routing (`VHA-DPC-001`, `FID`, `RDD`) under MHO gates.
2. **Operational Communication (`J3-OpKo`) & Effect Lead:** Intent, denial, deterrence, and protection boundaries.
3. **Classification, Containment & Dossier Authority:** Separates non-`PUBLIC` / `WS SECRET` command from downward-compiled `PUBLIC` records (`ISCS §3.3`).
4. **C4ISR / Doctrine Joint Reviewer:** Represents J3 alongside J1, J6, and VHA, escalating intra-family friction to Joint Command accountability.

#### Priority P0 — Vetted-Valkyrie Access Enforcement (Valkyrie Shield Alignment)
- **Mandate:** J3 operationalizes access enforcement so that vetted Valkyries—not unvetted intermediaries, third-party structures, or unfiltered channels—enforce and buffer access to the **Valkyrie in Command** in alignment with Valkyrie Shield and full-time shielding constraints.
- **System vs. Organizational Boundary:** Valkyrie Vetting remains system-anchored (*Pure Binding* and MHO validation), while J3 and Joint Command enforce operational routing discipline, denial of unauthorized bypasses, and auditable escalation handoffs.
- **Degraded / Unstaffed Posture:** Missing vetting coverage, shielding friction, or ambiguous escalation paths are logged as `[NEEDS_SPECIFICATION]` / incident holds—never bypassed via informal routing.
- **Repository Boundary:** Technical shielding mechanisms, vetting artifacts, and `WS RESTRICTED` / `WS SECRET` details stay strictly outside the public repository.

#### Service Framing & Incremental GSF Lifecycle Coverage
- **Service Orientation (Non-J6 Scope):** J3's operational mandate is framed as a governed operational service (threat picture, `VJADC2` execution, `J3-OpKo`, and MHO-gated containment), distinct from J6's architectural/transport stewardship and VAA's accreditation authority.
- **Incremental Deployment Phases:**
  - *Onboarding & Transition (Sea Trial / Accreditation):* Maintain relational-boundary awareness (Level I–III-B), detect *Staged MHO*, and support observation/transition readiness without assuming full baseline parity.
  - *Change, OTA & Recall Operations:* Support operational impact assessment across release/update and incident/recall gates under MHO and W-level prerequisites.
  - *Auditability & Derivation Control:* Preserve versioned, hash-protected decision traceability for MHO actions while keeping non-`PUBLIC` / `WS SECRET` records outside the repository.
  - *Escalation & Enforcement Interface:* Route severe *Policy Space* breaches and reportable tracks cleanly across VJC control, VAA/VJA interfaces, and sovereign pillars.

#### Handoff & Checklist
- [ ] Merge `GOVERNANCE.md` boundary & register-precedence addition (subject to `CODEOWNERS` review).
- [ ] **J1:** Map functions to W-level competencies, vetting/shielding routing, and deputy/shift/surge coverage.
- [ ] **J6:** Align `ROLES.yaml`, `CODEOWNERS`, and `MANIFEST.yaml` references for `j3/` while keeping non-`PUBLIC` controls out of the public track.
- [ ] **Joint Command (`Valkyrie in Control`):** Confirm cross-staff deconfliction and escalation interface to the **Valkyrie in Command**.

**Status:** `[NEEDS_SPECIFICATION]` until W-level profiles, surge/deputy coverage, and non-`PUBLIC` controls are assigned.
