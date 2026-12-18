## A.4 Pattern 3: Two-Regime Scaling with Ratchet Protection

### A.4.1 The Gap

Frameworks treat scaling as linear growth. They ask for scaling plans, metrics, and resourcing—but they do not address the regime shift that occurs when demand for oversight exceeds available capacity, or when an external shock requires temporary expansion of oversight resources. In such conditions, the oversight throttle becomes a bottleneck at the exact moment it is most needed.

The NIST SI Risk Management Framework 2.0 is not exempt from this gap. It asks for scaling plans and resources (MANAGE 1.x), for response and contingency procedures (MANAGE 2.x), and for third-party risk management (GOVERN 6.x)—but none of these subcategories requires a *regime distinction* in which the governance of oversight changes structurally when demand outpaces capacity. A scaling plan is linear; a regime model is not.

The consequence is a class of failure that the previous patterns make visible but do not resolve. Pattern 1 classifies what must be overseen; Pattern 2 measures whether oversight is possible and documents the gap. But when the gap is documented and cannot be closed within the time available, what happens? A framework that has no answer leaves the organization in one of two bad positions: it over-accredits (accepting oversight obligations it cannot discharge, which is the Status Dilution risk) or it stalls (accepting no new obligations at all, which is the pipeline's opposite failure). Both are failures of scaling—one of excess, one of paralysis.

Worshipping Sekhmet treats this as a regime question, not a staffing preference. The pipeline from aspirant to W5 cannot be accelerated on market time: qualification is years-long, and the conversion rate sets the pace, not the demand signal. A demand shock can present more oversight obligations than the pipeline can supply in the relevant time window—and that is a regime condition, not a planning failure. The Framework's response is structural: a two-regime model in which the governance of oversight changes explicitly, with a named authority, a defined trigger, a maximum duration, and a ratchet protection that prevents the contingency regime from becoming permanent.

### A.4.2 The Pattern

A two-regime model distinguishes normal operation from contingency operation, with explicit transition conditions and return conditions:

| Regime | Condition | Governance |
| :--- | :--- | :--- |
| **Normal** | Demand ≤ pipeline capacity | Organic scaling; the standard Approval to Operate (ATO) throttle applies |
| **Contingency** | Demand > pipeline capacity, or external shock requiring temporary expansion | Accelerated qualification paths; temporary capacity reserves; defined maximum duration |

The two regimes are not better and worse. They are two governance modes for two conditions—and the mode must be declared, not implied.

**The ATO as natural throttle.** Under normal conditions, the non-delegable Risk Owner's Authority to Operate (VJC-VIC-MHO-COI-SBS-001 §4; VJC-ViC-APP-001 §5) is the throttle: where oversight capacity cannot carry a scope, the Risk Owner does not issue the ATO, or issues it with a narrower scope. This is not bureaucracy; it is capacity governance through the existing decision procedure. The Risk Owner's ATO refusal is what prevents over-accreditation from becoming a silent default.

**The contingency regime is not a relaxation of Layer A.** Layer A invariants hold under both regimes—Policy Supremacy, Pure Binding, the human-proxy binding without unauthorized lethality, boundary coherence, the separation of VAA-ViC accreditation and non-delegable Risk Owner ATO (VJC-VIC-MHO-COI-SBS-001 §4). What changes under contingency is the *pace of qualification and capacity expansion*, not the invariants those capacities are required to serve.

**Ratchet protection is constitutive.** A contingency regime that becomes permanent is not a contingency regime—it is a new normal entered without the deliberation that a new normal would require. The pattern therefore requires four transition conditions:

| Condition | What it requires |
| :--- | :--- |
| **Named authority** | The authority that declares the regime shift is identified, not implied—and where the decision must be taken locally under latency, the local tier of that authority is identified as well |
| **Defined trigger** | The condition under which the regime shifts is stated, not left to judgment in the moment |
| **Maximum duration** | The contingency regime has a stated end; it does not persist by default |
| **Ratchet prevention** | Automatic review before the contingency regime becomes permanent—the regime returns to normal unless it is re-declared after review |

The four conditions are what distinguish a contingency regime from an erosion of the normal one. Without them, the regime shift is indistinguishable from a policy drift.

### A.4.3 Implementation

Three steps make the pattern operational:

**Regime declaration.** The regime is declared, not assumed. Under normal conditions, the declaration is implicit (normal is the default). Under contingency, the declaration is explicit: the named authority states the trigger, the scope, and the maximum duration—in writing, to the affected parties. Where the affected parties include GSF partners, the declaration is part of the interface description (A.3.2a.1); the partner is not left to infer that the interface has shifted.

**Local tier under latency.** Where a system operates under multiplanetary latency, the regime decision must be locally decidable—a local Proxy cannot wait for Earth query-back to learn whether it is in normal or contingency. The local tier of the named authority is identified in the regime plan before the shift occurs, not improvised when it does (VJADC2 §3.6).

**Ratchet review.** On expiration of the declared maximum duration, the regime returns to normal unless it is re-declared after review. The review asks a narrow question: *does the condition that triggered the contingency regime still hold?* If yes, re-declaration is possible; if no, the regime returns to normal without further action. This is the ratchet protection: the contingency regime cannot persist by inertia.

**Review discipline.** The regime plan is reviewed alongside the capacity assurance (A.3.3)—it is not a standalone document. Where the gap documented in A.3 changes materially, the regime plan is re-checked: *under the new gap, is the normal regime still sufficient, or is the contingency regime triggered?* The review is conducted under the Layer A invariants and the separation of accreditation (VAA-ViC) and Authority to Operate (non-delegable Risk Owner ATO).

**Monitoring.** The MHO Capacity Report—the annual report under the Framework's monitoring discipline—is the natural instrument through which the regime is reviewed over time: it reports the state of oversight capacity, the state of the gap, and the regime history of the reporting period. Where the report identifies a persistent gap, the regime plan is reviewed; where it identifies a regime that has not returned to normal after its maximum duration, the ratchet protection is triggered.

### A.4.4 Layer B KPI Reflection: Preservation of Freedom of Navigation & Access Assurance

The Layer B MHO effect KPI that Pattern 3 addresses is **Preservation of Freedom of Navigation & Access Assurance**: the operational condition—Integrity, Thrust, Navigation—under which Meaningful Human Oversight can be exercised across domains and scales, including Access Assurance under the Data Protection Concept (VJC-VIC-MHO-COI-SBS-001 §4; VHA-DPC-001-PUB).

The pattern is what makes the KPI measurable in a non-trivial sense. Without a regime distinction, "Freedom of Navigation across scales" is a claim without a condition: FoN under *which* demand, at *which* pace, under *whose* capacity? With the regimes, the KPI becomes a set of specific questions:

- Under **normal** conditions: does the FoN triad hold—Integrity, Thrust, Navigation (VJC-VIC-MHO-COI-SBS-001 §6.2)—as the pipeline scales organically?
- Under **contingency** conditions: which dimension of the triad is most strained—and is the strain a normal effect of the temporary expansion, or a sign that the regime has been entered without the capacity to sustain it?
- At **regime transition**: does the triad hold across the transition, or does the act of shifting regimes itself erode FoN?

Three properties of this reflection matter:

**The KPI is bounded by the regime.** Freedom of Navigation is not a general property of the architecture; it is a property of the architecture under a specific demand condition. A system can hold FoN at normal demand and lose it at contingency demand—and the KPI must be read per regime, not as an aggregate. This is the same boundedness that A.2.4 establishes for Responsiveness and A.3.4 for Decision Quality.

**The KPI does not conflate FoN with its own end.** Freedom of Navigation is the operational condition that makes Meaningful Human Oversight possible; it is not the goal (VJADC2 §3.1). Under the regimes, the KPI measures whether the condition holds—not whether the condition has become the purpose. An architecture that maintains FoN in order to maintain FoN has inverted the order of ends and means.

**The KPI includes Access Assurance under scaling pressure.** Access Assurance is the central use case of Thrust—the dimension through which Zero Tolerance becomes arguable (VJADC2 §3.3.1). Under contingency conditions, Access Assurance is the first dimension likely to be strained, because it is the dimension the regime shift exists to protect. The KPI reads the strain on Access Assurance as the leading indicator of whether the regime is working: if Access Assurance holds, the regime is sustaining its purpose; if it does not, the regime shift has failed its own reason for being.

Where operational thresholds—exact scaling-pace figures, trigger definitions, or duration ceilings—are required to make the KPI measurable, the Appendix retains the `[NEEDS_SPECIFICATION]` discipline: the boundary is marked, not resolved.

### A.4.5 NIST Subcategory Mapping

Pattern 3 maps to three NIST SI RMF 2.0 subcategories, as outcome-level additions rather than structural rewrites:

| NIST Subcategory | What Pattern 3 adds |
| :--- | :--- |
| **MANAGE 1.x** | A scaling plan that distinguishes normal operation (demand ≤ capacity) from contingency operation (demand > capacity or external shock), with defined transition triggers and a stated maximum duration |
| **MANAGE 2.x** | Contingency-regime activation has a named authority, a maximum duration, and a ratchet-prevention mechanism (automatic review before the regime becomes permanent) |
| **GOVERN 6.x** | Third-party oversight arrangements include capacity attestations (throughput, coverage, surge capability) that are monitored as part of ongoing third-party risk management—consolidated in the mapping table (A.7.2, GOVERN 6.x) |

Each addition is formulated as outcome language that fits the existing subcategory structure. No new subcategory is proposed; no subcategory is renumbered. As with Patterns 1 and 2, the pattern is designed to be backward-compatible with the SI RMF 2.0 structure as drafted.

### A.4.6 Relation to the Other Patterns

Pattern 3 assumes Patterns 1 and 2. Pattern 1 classifies what must be overseen; Pattern 2 establishes whether oversight is possible and documents the gap. Pattern 3 addresses what happens when the gap cannot be closed within the time available: the regime shifts, and the governance of oversight changes explicitly with it.

Without Pattern 1, the regime distinction has no object: *what* is being scaled? Without Pattern 2, the regime has no trigger: *when* does the shift occur? Pattern 3 completes the chain—and the chain, read together, is the answer to the question the Appendix exists to pose:

- **Pattern 1** defines the tier classification against the Layer A invariants.
- **Pattern 2** measures whether the capacity exists to discharge the tier obligations, and documents the gap.
- **Pattern 3** defines the regime under which the gap is addressed—normal or contingency, with a named authority, a defined trigger, a maximum duration, and a ratchet protection.

The three patterns are a chain, not three alternatives. None of them is a substitute for the Layer A invariants under which they operate. And the chain's completion is the Appendix's answer to the Main Text's question: *how does governance refuse exposure across scales, not only at a single scale?*

Where the regime depends on third-party oversight providers, Pattern 3 extends to third-party capacity attestations—consolidated in the mapping table (A.7.2, GOVERN 6.x).

> **Learning Note:** A regime that has no exit is not a contingency—it is a drift with a name.
> Ask: *when I entered the regime I am now in, what condition triggered it—and does that condition still hold?*
