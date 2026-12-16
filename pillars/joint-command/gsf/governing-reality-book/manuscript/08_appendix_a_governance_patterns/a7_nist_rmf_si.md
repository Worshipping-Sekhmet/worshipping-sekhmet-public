## A.7 Mapping to NIST SI RMF 2.0

### A.7.1 What This Section Does

The three patterns of A.2–A.4 each map to NIST SI RMF 2.0 subcategories in their own sections (A.2.5, A.3.5, A.4.5). This section brings the mappings together in one table and states the logic that governs all of them.

It does not propose a new subcategory. It does not renumber an existing one. The mapping is designed to be backward-compatible with the SI RMF 2.0 structure as drafted — every addition is outcome language that fits the existing structure.

### A.7.2 The Consolidated Mapping

The mapping uses four values in the *kind* column:

- **Add** — the subcategory already exists; the pattern adds outcome language to it.
- **Extend** — the subcategory already exists and covers part of the pattern's concern; the pattern extends its scope.
- **No equivalent** — no current subcategory addresses the pattern's concern; the pattern is a proposed addition, formulated as outcome language.
- **Anchor** — the subcategory is referenced by the pattern but not modified by it.

| Subcategory | Title (short) | Pattern | Kind | What the pattern adds |
| :--- | :--- | :--- | :--- | :--- |
| **GOVERN 2.1** | Roles and responsibilities documented | P1, P2 | Add | P1: autonomy tiers as documented role structure. P2: capacity assumptions in the role documentation (qualified personnel, coverage, throughput) validated against operational demand. |
| **GOVERN 2.2** | Training and competence | P2 | Extend | Capacity-relevant competence metrics — response latency, decision quality under load, rubber-stamping indicators — not only knowledge assessments. |
| **GOVERN 2.3** | Executive accountability | — | Anchor | Referenced by A.1 (the accountable role); not modified by any pattern. |
| **GOVERN 3.2** | Human-SI configuration | P1 | Add | Documented autonomy tiers classifying agent decision classes (autonomous, proxy-confirmed, escalation-required, prohibited) with corresponding oversight obligations. |
| **GOVERN 5.1** | Feedback and iterative review | P1–P3 | Anchor | Referenced by the pattern chain; not modified. |
| **GOVERN 5.2** | Continuous improvement | P1–P3 | Anchor | Referenced by the pattern chain; not modified. |
| **GOVERN 6.x** | Third-party risk management | P3 | Add | Third-party oversight arrangements include capacity attestations (throughput, coverage, surge capability) monitored as part of ongoing third-party risk management. |
| **MAP 2.2** | Oversight protocols | P1 | Add | Pause-and-confirm triggers at defined consequence thresholds, not only at the start of a task chain. |
| **MEASURE 2.x** | Measurement requirements | P2 | Add | Capacity-assurance measurement: for each high-impact system, the organization estimates presented demand and human processing capacity under normal and surge conditions, and documents the gap. |
| **MEASURE 3.3** | Override measurement | P1 | Extend | Override measurement extended to include drift detection across delegation chains and latency of human intervention relative to agent action cadence. |
| **MANAGE 1.1** | Authorization decisions | P1 | Extend | Authorization decisions that account for cumulative consequence across chained actions, not only per-action authorization. |
| **MANAGE 1.x** | Scaling plan | P3 | Add | A scaling plan that distinguishes normal operation (demand ≤ capacity) from contingency operation (demand > capacity or external shock), with defined transition triggers and a stated maximum duration. |
| **MANAGE 2.4** | Deactivation procedures | P1 | Extend | Deactivation procedures that address sub-agent termination and cascade containment, not only primary agent shutdown. |
| **MANAGE 2.x** | Contingency response | P3 | Add | Contingency-regime activation has a named authority, a maximum duration, and a ratchet-prevention mechanism (automatic review before the regime becomes permanent). |

### A.7.3 The Logic Behind the Mapping

Four principles govern every entry in the table.

**Outcome language, not structural rewrite.** Each addition is formulated as an outcome the organization must achieve — not as a new requirement category. The existing subcategory structure is unchanged.

**No new subcategory.** No entry in the table proposes a new subcategory. Where no current subcategory addresses the pattern's concern, the pattern is formulated as outcome language that can be added to an adjacent subcategory — or it is stated as a proposed addition to the existing subcategory that is closest in scope. The table does not claim that the SI RMF 2.0 draft has an empty slot for it.

**No renumbering.** No subcategory is renumbered, renamed, or moved. The mapping is additive.

**Anchor entries do not modify.** Where the table lists a subcategory as *Anchor*, the pattern references the subcategory but does not change it. Anchor entries are there for the traceability of the argument — not as proposed changes.

### A.7.4 What the Mapping Does Not Claim

- **It does not claim the SI RMF 2.0 draft is deficient by omission.** The mapping is offered as outcome language the draft could carry; whether the draft adopts it is a matter for the NIST process, not for this Appendix.
- **It does not claim the patterns are complete.** They address the agent gap and the capacity gap; other gaps exist and are not claimed to be covered.
- **It does not claim the WS framework is mapped.** The mapping runs from the patterns to the SI RMF 2.0 subcategories. It does not map the Worshipping Sekhmet framework to the SI RMF 2.0 — that would be a different exercise, and it is not what this Appendix is for.

### A.7.5 The Agent Gap and the Capacity Gap

Two gaps the mapping addresses are worth naming explicitly.

**The agent gap.** The SI RMF 2.0 draft acknowledges agentic architectures in its narrative sections and appendix list — but no Core subcategory mentions agents, delegated authority, non-human identity, action-level logging, or inter-agent interactions. Agent-related concepts sit in the Core without agent-specific outcome language. Patterns 1 and 3 address this gap at the subcategory level: GOVERN 3.2, MAP 2.2, MEASURE 3.3, MANAGE 1.1, MANAGE 2.4 (P1); MANAGE 1.x, MANAGE 2.x (P3).

**The capacity gap.** The draft asks for documented roles, training and competence records, and monitoring and testing — but none of these requires the deployer to estimate presented demand against available human throughput, or to document what happens to decisions that cannot be covered. A role can be documented and unfilled; a competence can be certified and insufficient. Pattern 2 addresses this gap: GOVERN 2.1, GOVERN 2.2, MEASURE 2.x.

### A.7.6 Relation to the Other Appendix Sections

- **A.2.5, A.3.5, A.4.5** carry the per-pattern mappings from which this consolidated table is drawn. The consolidated table does not replace them; it brings them together.
- **A.5** frames the Layer B triad as the measurement surface. A.7 translates the triad's patterns into the SI RMF 2.0 subcategory structure — the measurement surface in the language of the framework it is offered to.
- **A.6** anchors the refusal logic in public sources. A.7 anchors the pattern structure in the SI RMF 2.0 subcategories — the two anchorings are complementary: one normative, one structural.
- **A.8** closes the Appendix by relating the patterns to the Main Text. A.7 is the section that connects them to the framework the Appendix is in conversation with.

> **Learning Note:** A mapping is not a translation. It is a claim about where a concern belongs — and what it would change if it were adopted.
> Ask: *for the concern I am mapping, is the subcategory the right home — or does the mapping only work because the concern has nowhere better to go?*
