## A.2 Pattern 1: Autonomy Tiers and Delegated Authority

### A.2.1 The Gap

Contemporary AI risk management frameworks define who is responsible for oversight, but not what an agentic system is authorized to decide on its own. The NIST SI Risk Management Framework 2.0 acknowledges agentic architectures in its narrative sections and in the appendix list, but no Core subcategory mentions agents, delegated authority, non-human identity, action-level logging, or inter-agent interactions. Agent-related concepts sit in the Core without agent-specific outcome language.

This is not a minor omission. For systems that execute multi-step plans, spawn sub-agents, and chain actions over extended time horizons, the governance vacuum opens at the exact point where oversight is most needed: not at the start of a task chain, where a human can still intervene, but at the cumulative consequence of chained decisions that no single action-level authorization was designed to see. The SI RMF 2.0 as drafted asks for documented oversight roles and per-action authorization; what it leaves unanswered is the cumulative question.

Worshipping Sekhmet addresses this gap structurally—not by adding a new principle, but by treating autonomy as a configuration artefact under the Layer A invariants (VJC-VIC-MHO-COI-SBS-001 §4). Layer A already establishes the non-negotiable outer stability corridor: Policy Supremacy, Pure Binding, the human-proxy binding without unauthorized lethality, boundary coherence (Levels I, II, III-A, III-B / ACC-R). What Layer A does not specify is how an agentic system's decision classes are classified against that corridor. That is what the Autonomy Tiers supply.

### A.2.2 The Pattern

Classify every agentic decision class into one of four tiers, each with a corresponding oversight obligation:

| Tier | Decision class | Oversight obligation |
| :--- | :--- | :--- |
| **T1** | Autonomous within a declared envelope | Logging; post-hoc review |
| **T2** | Proxy-confirmed before action | Real-time human confirmation at the point of effect |
| **T3** | Escalation-required | Human decision at a defined consequence threshold |
| **T4** | Prohibited | No execution permitted, regardless of authorization |

The tiers are not a preference scale. They are a classification of *what a system may decide*, and each tier carries a distinct obligation that cannot be discharged by a lower tier's controls. A T3 decision is not a T2 decision with a longer delay; it is a decision that cannot be taken at T2 at all, because the consequence threshold has been crossed and the accountability must sit with a named human authority rather than with a confirmation click.

The tier assignment is a *configuration artefact*, not a policy statement. It belongs to the system's accreditation record, is reviewed at accreditation, and is re-validated on significant system change. This is what makes the pattern auditable: the question is not "does the system have a policy on autonomy?" but "what are this system's T1–T4 classifications, who assigned them, and when were they last re-validated?"

### A.2.3 Implementation

Three steps make the pattern operational:

**Classification.** For each agentic system, enumerate the decision classes the system can exercise, and assign each class to a tier. The classification is documented in the system's accreditation record. Where a decision class is not yet classifiable—because the consequence threshold is contested, or because the system's behaviour under a class is not yet characterized—the class is marked `[NEEDS_SPECIFICATION]` rather than defaulted to T1.

**Envelope definition.** For T1 and T2 decisions, define the declared envelope within which the tier applies: which actions are permitted autonomously, under which conditions, and where the envelope ends. An envelope that cannot be stated is not an envelope; it is an unexamined assumption.

**Re-validation.** Re-validate tier assignments on significant system change (model update, new tool access, new delegation chain, new sub-agent class) and at defined intervals. The re-validation is documented, and the question it asks is narrow: *does the tier assignment still describe what the system actually decides?*

**Review discipline.** Tier assignments are reviewed under the Layer A invariants—in particular the human-proxy binding without unauthorized lethality and the separation of accreditation (VAA-ViC) and Authority to Operate (non-delegable Risk Owner ATO, VJC-VIC-MHO-COI-SBS-001 §4). The tier assignment is part of the ATO record, not a separate document.

### A.2.4 Layer B KPI Reflection: Responsiveness & Intervention Readiness

The Layer B MHO effect KPI that Pattern 1 addresses is **Responsiveness & Intervention Readiness**: override, safe stop, and escalation faster than critical system dynamics, including local autonomy and post-hoc integrity checks under multiplanetary latency (VJC-VIC-MHO-COI-SBS-001 §4).

The pattern is what makes the KPI measurable in a non-trivial sense. Without tier classification, "intervention readiness" is a claim without an object: readiness for *what*, faster than *which* dynamics? With the tiers, the KPI becomes a set of specific questions:

- For **T2** decisions: does human confirmation arrive faster than the system's action cadence, under normal and degraded conditions?
- For **T3** decisions: does escalation reach a named human authority before the consequence threshold is crossed—not after?
- For **T4** decisions: is prohibition enforced structurally (no execution path exists), rather than by policy alone?

Three properties of this reflection matter:

**The KPI is bounded by the tiers.** Responsiveness is not a general property of the system; it is a property of each tier's obligation. A system can be highly responsive at T2 and entirely unresponsive at T3—and the KPI must be read per tier, not as an aggregate.

**The KPI includes latency under multiplanetary conditions.** Where a system operates under latency, the post-hoc integrity check is part of the readiness question—not because it replaces real-time intervention, but because the binding must remain accountable across the latency gap (VJADC2 §3.6).

**The KPI does not relax Layer A.** Readiness is measured within the Layer A invariants; it cannot be traded against them. A system that is highly responsive but fails the human-proxy binding without unauthorized lethality is not a partially compliant system—it is outside Layer A, and the KPI is not applicable.

Where operational thresholds—exact cadence figures, consequence-threshold definitions, or restricted escalation paths—are required to make the KPI measurable, the Appendix retains the `[NEEDS_SPECIFICATION]` discipline: the boundary is marked, not resolved.

### A.2.5 NIST Subcategory Mapping

Pattern 1 maps to five NIST SI RMF 2.0 subcategories, as outcome-level additions rather than structural rewrites:

| NIST Subcategory | What Pattern 1 adds |
| :--- | :--- |
| **GOVERN 2.1** | Autonomy tiers recorded as documented role structure — the tier classification is part of the role and responsibility record, not a separate policy statement |
| **GOVERN 3.2** | Documented autonomy tiers that classify agent decision classes (autonomous, proxy-confirmed, escalation-required, prohibited) with corresponding oversight obligations |
| **MAP 2.2** | Oversight protocols that specify pause-and-confirm triggers at defined consequence thresholds, not only at the start of a task chain |
| **MEASURE 3.3** | Override measurement extended to include drift detection across delegation chains and latency of human intervention relative to agent action cadence |
| **MANAGE 1.1** | Authorization decisions that account for cumulative consequence across chained actions, not only per-action authorization |
| **MANAGE 2.4** | Deactivation procedures that address sub-agent termination and cascade containment, not only primary agent shutdown |

Each addition is formulated as outcome language that fits the existing subcategory structure. No new subcategory is proposed; no subcategory is renumbered. This is deliberate—the pattern is designed to be backward-compatible with the SI RMF 2.0 structure as drafted, so that it can be adopted without a structural rewrite.

### A.2.6 Relation to the Other Patterns

Pattern 1 defines *what* override requires—which decisions require which kind of human intervention. It does not answer whether override is *possible*: a T2 obligation that cannot be met because no qualified human is available within the required latency is not a T2 obligation in practice, but a gap between what the tier requires and what the organization can supply. That gap is the subject of Pattern 2 (Capacity Assurance for Human Oversight, A.3).

Nor does Pattern 1 answer how oversight scales when demand exceeds capacity. Pattern 3 (Two-Regime Scaling with Ratchet Protection, A.4) addresses the regime shift that occurs when demand for oversight outpaces available capacity—and the ratchet protection that prevents a contingency regime from becoming permanent.

The three patterns are a chain: Pattern 1 classifies what must be overseen, Pattern 2 establishes whether oversight is possible, Pattern 3 defines how oversight is sustained when pressure rises. None of them is a substitute for the Layer A invariants under which they operate.

> **Learning Note:** An autonomy tier is not a permission level. It is a statement of where accountability sits.
> Ask: *for each decision my system makes, who is answerable for the cumulative consequence—and does the tier assignment say so?*
