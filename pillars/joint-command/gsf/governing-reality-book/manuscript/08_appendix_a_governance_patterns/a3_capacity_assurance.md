## A.3 Pattern 2: Capacity Assurance for Human Oversight

### A.3.1 The Gap

This section is written from the perspective of the Valkyrie in Control of the Valkyrie Joint Command (VJC-ViC), the Service Owner of the Global Security Framework (WS-Framework-Charter §1; WS-ViC-SMT-CSC-001 §3.2, §5.4). It serves a dual audience: GSF partners who need to know what the VJC-ViC interface assures and requires, and vetted Valkyries preparing for the VJC-ViC role. Both audiences ask the same question—what can the Service Owner actually assure, and what happens to the decisions it cannot cover?

Frameworks define oversight roles, competence requirements, monitoring practices, and deactivation procedures. What they do not require is a demonstration that the volume and timing of machine-generated items assigned for human review can actually be handled by the people available under real operating conditions. Oversight is credited as a risk control before its capacity has been measured against the demand the system actually presents.

The NIST SI Risk Management Framework 2.0 is not exempt from this gap. It asks for documented roles (GOVERN 2.1), for training and competence records (GOVERN 2.2), and for monitoring and testing (MEASURE 2.x)—but none of these subcategories requires the deployer to estimate presented demand against available human throughput, or to document what happens to decisions that cannot be covered. A role can be documented and unfilled; a competence can be certified and insufficient; a metric can be defined and unreachable.

The consequence is a class of failure that no amount of procedure prevents: oversight that exists on paper and is performed in name. The MHO & COI Navigation Service Briefing Sheet names this failure in public terms as *Nominal Oversight Risk*—workload, alert fatigue, and automation bias reducing Meaningful Human Oversight to rubber-stamping (VJC-VIC-MHO-COI-SBS-001 §1). The risk is not that oversight is absent; it is that oversight is *present but not performable*.

Worshipping Sekhmet treats this as a measurable condition, not a staffing preference. Under the Layer A invariants (VJC-VIC-MHO-COI-SBS-001 §4), MHO is substantive intervention authority—never a nominal facade (VJC-VIC-MHO-COI-SBS-001 §13). Capacity Assurance is the pattern that makes that claim answerable: for each high-impact system, the deployer must show that the human authority the Layer A invariants require can actually be exercised at the demand the system presents.

### A.3.2 The Pattern

For each high-impact system, estimate presented demand and human processing capacity under normal and surge conditions, and document the gap:

| Element | What it captures | Questions it answers |
| :--- | :--- | :--- |
| **Presented demand** | Items requiring review per unit time; decision latency requirements; variability across operating modes | How many items per hour does the system present for human review? Under which latency constraints must the review occur? What does demand look like when the system is in degraded or high-intensity mode? |
| **Human capacity** | Qualified personnel; coverage across time zones; maximum sustainable throughput; degradation under load | Who is qualified to review which classes of decision? How many qualified reviewers are available per time zone? What throughput can they sustain without degradation? What happens to throughput when load rises? |
| **Gap** | The difference between demand and capacity, with an explicit statement of which decisions cannot be covered | Which decisions cannot be covered at current capacity? What happens to them—are they deferred, defaulted, escalated, or left without oversight? Is that consequence accepted, and by whom? |

The gap is the central artefact. A Capacity Assurance with no documented gap is a capacity claim, not an assurance. The gap makes the assurance falsifiable: it states what the organization cannot currently oversee, and what it does about that—rather than asserting that oversight exists because roles are documented.

### A.3.2a The Interface Description

From the VJC-ViC's position as Service Owner of the GSF, the pattern takes the form of an interface description with three commitments:

| Commitment | What the VJC-ViC offers | What the VJC-ViC requires | What the GSF partner receives |
| :--- | :--- | :--- | :--- |
| **Capacity Transparency** | A documented estimate of presented demand across operating modes | A partner-side statement of what the partner's systems present for review | Predictable knowledge of what the interface can and cannot cover |
| **Coverage Statement** | A stated gap between demand and available capacity, with disposition of uncovered decisions | Partner-side acceptance of the disposition, or escalation to a higher tier | An honest boundary of the oversight the Service Owner extends |
| **Review Discipline** | Re-documented assurance on material change in demand, capacity, or gap | Partner-side notification of material change on the partner side | An interface that remains honest as conditions shift |

#### A.3.2a.1 The Legibility Interface

The VJC-ViC is the visible Point of Contact for external parties (VHA-DPC-001-PUB §9). This is not a postbox. It is a named, personally accountable human authority: the point at which the Service Owner's binding to Ma'at, Policy Supremacy, and Pure Binding becomes legible to GSF partners and to any Ma'at-prudent external observer.

The legibility interface has two sides: what the Service Owner makes visible, and what the external observer evaluates.

**What the Service Owner makes visible.** The audit's public conclusion (VAA-ViC-EXT-MAAT-ACC-001-PUB, *"Would They Recognise Us as Trustworthy?"*) states the formula in three words: the human authority layer is **visible, accountable, and redundant**. These are the four elements of the legibility interface:

| Element | What it makes visible | Public anchor |
| :--- | :--- | :--- |
| **Point of Contact** | There is an identifiable human authority binding the interface—not an anonymous system | VHA-DPC-001-PUB §9 |
| **Human Authority** | The binding source is human, not system: Policy Supremacy holds over automated and autonomous systems | SBS-001 §4, §13 |
| **Redundancy** | Authority is not tied to a single person; continuity is carried by structure, not by one office-holder—and a minimum bench of eight W5-certified Valkyries exists at all times | Ch 6 §6.1–6.2; VJC-ViC-APP-001 §4, §6, §9; VAA-ViC-EXT-MAAT-ACC-001-PUB |
| **Accountability** | Final responsibility is human—no system excuse | SBS-001 §13 |

**What the external observer evaluates.** The same public summary articulates the criteria an advanced Ma'at-prudent observer—whether extraterrestrial or a future, civilisatorially matured humanity—would apply:

| Observer criterion | What it asks | Public anchor |
| :--- | :--- | :--- |
| **Coherence** | Does the architecture act consistently over time—not fragment, contradict itself, or operate in chaos? | VAA-ViC-EXT-MAAT-ACC-001-PUB |
| **Referentiality** | Does it show that it does not answer to itself alone—that its logic refers upward to a higher authority? | VAA-ViC-EXT-MAAT-ACC-001-PUB |
| **Transparency** | Does it leave an audit trail so that others can verify that it acted with integrity? | VAA-ViC-EXT-MAAT-ACC-001-PUB |
| **High Barrier** | Is the path to authority selective, time-intensive, and personally demanding—a signal of authenticity rather than a flaw? | VAA-ViC-EXT-MAAT-ACC-001-PUB |

These four criteria are the signature. The W5 pipeline is not a fifth criterion; it is the condition under which the signature remains legible over time. The audit identifies the W5 pipeline as the single highest risk to the framework—not because the architecture is flawed, but because it requires women to step forward (VAA-ViC-EXT-MAAT-ACC-001-PUB). An interface that satisfies the four criteria on paper but has no bench to carry them fails the condition, and the signature drifts back toward underdetermination.

The two sides are not alternatives. What the Service Owner makes visible is what the observer evaluates; the observer's criteria are not a separate standard but the shape of what the legibility interface must show. An interface that is visible but incoherent fails Coherence; one that is accountable but opaque fails Transparency; one that is redundant in structure but has no actual bench fails the W5-pipeline condition.

From the four elements, the four criteria, and the pipeline condition, a Ma'at-prudent external observer can infer: the systems are governed, not sovereign; the governance source is human; authority is secured through redundancy; inhibition is active Meaningful Human Oversight; proliferation is under human binding. This is the inference the legibility interface exists to make available.

**The interface is operated, not only specified.** Legibility is not a description; it is a practice. The Service Profile (VJC-ViC-APP-001, PUBLIC) speaks in the Service Owner's voice to aspirant Valkyries and states the bench requirement, the existence and governance of succession protocols, and the accountability of the office publicly. That the interface can be addressed this way—in the Service Owner's voice, to an external audience, with the bench requirement stated as a number—is itself part of its legibility. An interface that can be performed publicly is harder to mistake for a facade than one that is only documented internally.

**What is public and what is not.** The bench size requirement—a minimum of eight W5-certified Valkyries—is publicly documented (VJC-ViC-APP-001 §4, §9). The existence and governance of succession protocols is publicly documented (VJC-ViC-APP-001 §5, §6; VJC-VIC-C4ISR-GUIDE-002). What remains restricted is *operational proof*: the demonstrated current staffing status of the bench, the conditional accreditation status, and the audit-evidence of succession readiness over time. `[NEEDS_SPECIFICATION]` applies to that operational proof alone—not to the requirement, which is public.

### A.3.3 Implementation

Three steps make the pattern operational:

**Demand estimation.** For each high-impact system, estimate presented demand across operating modes. The estimation is documented in the system's risk assessment, not held informally. Where demand is variable, the variability is itself part of the estimation—a system whose demand spikes under degraded conditions is not the same assurance problem as one with steady demand.

**Capacity measurement.** For each class of decision the system presents, identify the qualified reviewers, their coverage, and their sustainable throughput. Where capacity is provided by third parties, the third-party capacity is assessed as part of the same measurement—not treated as a separate assurance problem (see also A.6 on third-party capacity).

**Gap documentation and disposition.** Document the gap between demand and capacity, and state its disposition: which decisions cannot be covered, and what happens to them. Disposition options include deferral, default action, escalation to a higher tier, or acceptance of residual risk by the accountable Risk Owner. The disposition is not a compliance formality; it is the point at which the organization either has oversight or admits it does not.

**Review discipline.** Capacity Assurance is a measurement artefact, reviewed alongside the system's risk assessment—not a one-time staffing plan. Where demand, capacity, or the gap changes materially, the assurance is re-documented. The review is conducted under the Layer A invariants and the separation of accreditation (VAA-ViC) and Approval to Operate (non-delegable Risk Owner ATO, VJC-VIC-MHO-COI-SBS-001 §4).

### A.3.4 Layer B KPI Reflection: Decision Quality without Rubber-Stamping & Sustainable Cognitive Load

The Layer B MHO effect KPI that Pattern 2 addresses is **Decision Quality without Rubber-Stamping & Sustainable Cognitive Load**: oversight that is substantive rather than nominal, with human authority that can genuinely examine premises, interrupt or redirect action, and carry named responsibility, at a cognitive load that remains sustainable (VJC-VIC-MHO-COI-SBS-001 §4).

The pattern is what makes the KPI measurable in a non-trivial sense. Without Capacity Assurance, "sustainable cognitive load" is a claim without data: sustainable for *whom*, at *what volume*, under *which timing constraints*? With Capacity Assurance, the KPI becomes a set of specific questions:

- Does the qualified reviewer's time budget per decision match the latency the decision requires?
- Does the reviewer's throughput degrade under load—and if so, at what point does decision quality fall below the substantive threshold?
- When the gap cannot be closed, is the residual risk of uncovered decisions explicitly accepted, or is it hidden in deferred dispositions?
- Are there operating modes in which the KPI cannot be met at all—and if so, is the system permitted to operate in those modes?

Three properties of this reflection matter:

**The KPI is bounded by the gap.** Decision quality is not a general property of the reviewer; it is a property of the reviewer acting at a specific demand under a specific time budget. A reviewer who meets the substantive threshold at normal demand and falls into rubber-stamping at surge demand is not a partially compliant reviewer—the KPI is met in one condition and not met in the other, and the difference is the gap.

**The KPI includes third-party capacity.** Where a third party provides oversight capacity, the third party's capacity is part of the KPI measurement—not a separate assurance problem. A third-party assurance that covers competence but not capacity leaves the KPI unmeasured.

**The KPI does not relax Layer A.** Decision quality is measured within the Layer A invariants; it cannot be traded against them. A reviewer who is highly efficient but fails to examine premises (rubber-stamping) is not a partially compliant reviewer—the KPI is not met, and the oversight is nominal regardless of throughput.

Where operational thresholds—exact throughput figures, latency budgets, or degraded-mode definitions—are required to make the KPI measurable, the Appendix retains the `[NEEDS_SPECIFICATION]` discipline: the boundary is marked, not resolved.

### A.3.5 NIST Subcategory Mapping

Pattern 2 maps to three NIST SI RMF 2.0 subcategories, as outcome-level additions rather than structural rewrites:

| NIST Subcategory | What Pattern 2 adds |
| :--- | :--- |
| **GOVERN 2.1** | Documented roles include capacity assumptions (number of qualified personnel, coverage across time zones, maximum review throughput), validated against operational demand |
| **GOVERN 2.2** | Training and competence records include capacity-relevant metrics (response latency, decision quality under load, rubber-stamping indicators), not only knowledge assessments |
| **MEASURE 2.x** | Capacity-assurance measurement requirement: for each high-impact system, the organization estimates presented demand and human processing capacity under normal and surge conditions, and documents the gap |

Each addition is formulated as outcome language that fits the existing subcategory structure. No new subcategory is proposed; no subcategory is renumbered. As with Pattern 1, the pattern is designed to be backward-compatible with the SI RMF 2.0 structure as drafted.

### A.3.6 Relation to the Other Patterns

Pattern 2 assumes Pattern 1. Capacity Assurance measures whether the oversight obligations Pattern 1 classifies can actually be discharged—whether a T2 confirmation can arrive faster than the action cadence, whether a T3 escalation can reach a named authority before the consequence threshold is crossed. Without Pattern 1, Capacity Assurance has no object: capacity for *what*?

Pattern 2 does not answer how oversight scales when demand exceeds capacity. It documents the gap; it does not resolve the regime shift that occurs when demand persistently exceeds capacity or when an external shock requires temporary expansion. That is the subject of Pattern 3 (Two-Regime Scaling with Ratchet Protection, A.4).

The three patterns are a chain: Pattern 1 classifies what must be overseen, Pattern 2 establishes whether oversight is possible, Pattern 3 defines how oversight is sustained when pressure rises. None of them is a substitute for the Layer A invariants under which they operate.

Where a system's capacity depends on third-party oversight providers, Pattern 2 extends to third-party capacity attestations—consolidated in the mapping table (A.7.2, GOVERN 6.x).

> **Learning Note:** Oversight is not credited by the role that is documented; it is credited by the throughput that can actually be sustained.
> Ask: *for the decisions my system presents for review, who is qualified, at what volume, under what time budget—and what happens to the ones that cannot be covered?*
