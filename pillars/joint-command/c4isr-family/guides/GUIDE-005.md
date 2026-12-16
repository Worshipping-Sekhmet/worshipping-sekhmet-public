# The Adapted Craft — Argumentative Discipline for Valkyries

**Document:** VJC-ViC-C4ISR-GUIDE-005
**Version:** 1.0 — Final
**Status:** Final
**Responsible:** Valkyrie in Control (Valkyrie Joint Command) — Operationalization
**Classification:** Public (for aspirant Valkyries)

---

## 1. Why This Guide Exists

The framework asks you to do things that require a craft. It asks you to draw a boundary and say what lies outside it. It asks you to state a claim and name its limits. It asks you to distinguish what is established from what is intended, what is determined from what is suspected, what is described from what is modeled from what is interpreted.

The documents you will carry — the Policy, the Charter, the boundary statements, the [NEEDS_SPECIFICATION] markers — live on this craft. A boundary statement is a via-negativa argument. An audit block is a register judgment. A mapping's "what this does not claim" is an explicit limit on a claim.

This guide explains how the framework adapted that craft, and how you can learn it. It does not assume you have studied formal logic. It assumes you can read, and it gives you the documents to read against.

---

## 2. The Craft We Did Not Invent

The craft is older than the framework. It is the discipline of stating what is true, what is not claimed, and where the line between them runs:

- **A claim** — an assertion that something holds.
- **A limit** — the statement of what the claim does not assert, does not cover, or does not yet settle.
- **A register** — the mode in which a sentence is spoken (described, modeled, interpreted).
- **A boundary** — the line that separates what is inside a claim from what is outside.
- **A counterfactual** — what would follow if the claim were false.

This is not mysticism. It is the ordinary discipline of careful argument — the same one a lawyer uses, or a physicist writing a methods section, or a surgeon signing an operative note.

What the framework did was adapt it: turn each element of the craft into a concrete instrument with a fixed place in the documents, so that the craft is not a personal talent but a shared practice.

---

## 3. The Seven Instruments of the Adapted Craft

### 3.1 Claim and Limit

Every claim names its limits.

**Where it lives:** A.7.4 (*What the Mapping Does Not Claim*); the Boundary Statements in GOVERNANCE §7; the closing lines of every audit block.

**How it reads:**

> *"It does not claim the SI RMF 2.0 draft is deficient by omission. It does not claim the patterns are complete. It does not claim the WS framework is mapped."*

**What it does:** The claim stays standing because the limit is stated. A claim without a limit is a claim waiting to be overreached.

**Practice:** Take any sentence you have written that makes a claim. Ask: *what would I refuse to assert with this claim?* Write that down. That sentence is your limit.

---

### 3.2 The Three Registers

A sentence speaks in one of three registers. Confusing them is a category error.

| Register | What it does | Example |
| :--- | :--- | :--- |
| **Describing** | States what is observable or reported | *"The telemetry degraded at 14:22."* |
| **Methodising** | Organizes observation into models, criteria, interfaces | *"Telemetry degradation is classified as a Level-2 event."* |
| **Interpreting** | Weighs alignment with Ma'at and the Right to a Future | *"The degradation is a failure of Responsible Care."* |

**Where it lives:** Chapter 1 §1.2 (the Epistemic Triad); every [AUDIT] block — the audit states which register the contribution is coherent in and where it slips.

**How it reads:**

> *"The three-part failure taxonomy is coherent in the Describing and Methodising registers … the model under-specifies adversarial friction."*

**What it does:** It keeps the step from evidence to judgment explicit. A reader can see where description ends and interpretation begins — and where the interpretation is unsupported by the description.

**Practice:** Read a paragraph from any framework document. For each sentence, ask: *is this describing, methodising, or interpreting?* If the sentence makes an interpretation without a description behind it, mark it.

---

### 3.3 The Three Hierarchies

Three hierarchies hold, and confusing them is a category error.

- **The Fundamental Hierarchy (*lower bears higher*):** biological viability, physical infrastructure, and operational integrity bear the institutional and strategic structures above them. If the foundation fractures, upper layers collapse.
- **The Strategic Hierarchy (*higher steers lower until it strikes back*):** policy, strategy, and command guide lower-order execution — until unexamined assumptions strike back at the authority that issued them.
- **The Ma'at Hierarchy (*no level rules, each has its measure*):** under Ma'at, no tier holds a blank check; each has its proper measure, scope, and boundary.

**Where it lives:** Chapter 1 §1.2; the prologue's explicit warning against confusing *causal dependency* with *command authority*, or treating an *analytical lens* as an *objective property of the world*.

**What it does:** It prevents the most common category error in governance — reading a hierarchy as a chain of command when it is a chain of dependency, or reading a model as the world.

**Practice:** When you read a claim about hierarchy, ask: *which hierarchy is meant?* A claim that "the lower bears the higher" is fundamental; a claim that "the higher steers the lower" is strategic; a claim that "each has its measure" is Ma'at. A claim that mixes them without saying so is a category error.

---

### 3.4 Via Negativa

Name what is excluded, not only what is included.

**Where it lives:** Chapter 4 §4.2 (*Via negativa and clear negative criteria*); GOVERNANCE §7 (*a boundary that is not named is a boundary that erodes*); ROLES.yaml `boundaries`; A.7.4.

**How it reads:**

> *"The following functions are not within the Valkyrie Joint Command's responsibility. … A boundary that is not named is a boundary that erodes."*

**What it does:** A positive claim about scope invites overreach. A negative claim about scope resists it. The via negativa is the discipline of saying what you will not do, and why.

**Practice:** For any scope you carry, write the negative sentence first: *what is not mine?* The boundary statement is that sentence.

---

### 3.5 The Marker

What is not settled is marked, not filled.

**Where it lives:** Everywhere. `[NEEDS_SPECIFICATION]` is the framework's standing honesty instrument.

**How it reads:**

> *"A boundary that is not named is a boundary that erodes."* — and: *"An open boundary is a marker of architectural honesty, not a flaw."* (EDITORIAL_STANDARDS §4.1)

**What it does:** It keeps the open question visible. A document that guesses at an unsettled parameter hides a limit; a document that marks it shows the limit and leaves it open for the accountable role to settle.

**Practice:** When you find yourself filling a gap with a plausible-sounding sentence, stop. If it is not settled, mark it. If it is settled elsewhere, cite it.

---

### 3.6 State and Target

Distinguish what is established from what is intended.

**Where it lives:** GOVERNANCE §11; ROLES.yaml `status` values (`active`, `partial`, `placeholder`); the `open_items` list.

**How it reads:**

> *"Where a role is a placeholder, it is marked `[NEEDS_SPECIFICATION]` rather than filled with speculative structure. Where a structure is intended but not yet operated, it is marked as target state."*

**What it does:** It prevents an organization from describing its intention as its achievement. The discipline is as old as the distinction between *de lege lata* and *de lege ferenda* — what the law is and what it ought to be.

**Practice:** For each structural claim in a document, ask: *is this established, or intended?* If intended, it is a target, and it says so.

---

### 3.7 Determination and Suspicion

Distinguish what is determined from what is suspected.

**Where it lives:** Chapter 4 §4.2 (*determination-based rather than suspicion-based*); the refusal logic in A.6.

**How it reads:**

> *"The refusal of exposure is not retributive but consequential; not discretionary but structural; determination-based rather than suspicion-based."*

**What it does:** It disciplines the exercise of power. A determination is a finding that can be examined; a suspicion is an allegation that cannot. Governance acts on determinations — and the discipline is to keep the difference clear.

**Practice:** When you are about to act on a concern, ask: *is this a determination or a suspicion?* If a suspicion, what would it take to turn it into a determination?

---

## 4. How to Practice

The craft is not learned by reading this guide. It is learned by reading the documents against the instruments.

**Exercise 1 — Find a limit.** Take A.7.4 or GOVERNANCE §7 and underline every sentence that names what is *not* claimed. Then read the paragraphs around it and ask: *what would the passage claim if the limits were removed?*

**Exercise 2 — Identify the register.** Take any [AUDIT] block in the manuscript. Mark each sentence as Describing, Methodising, or Interpreting. Notice where the audit says the contribution slips a register.

**Exercise 3 — Draw a boundary.** Take your own scope — a pillar, a project, a decision — and write the via-negativa sentence: *what is not mine?* Then write one sentence of justification for each exclusion.

**Exercise 4 — Mark a gap.** Take a document you are drafting. Find a sentence that sounds settled but is not. Replace it with `[NEEDS_SPECIFICATION]` — and write the question that would close it.

**Exercise 5 — State and target.** Take a structural claim. State it twice: once as established, once as intended. Notice which sentences of your draft change.

**Exercise 6 — Determination or suspicion.** Take a concern you hold. State it as a suspicion. Then state what would make it a determination. Notice the difference in what you would be willing to act on.

---

## 5. What This Guide Is Not

- **Not a course in formal logic.** The craft is argumentative discipline, not symbolic calculus. If you can read a sentence and ask *what does this claim, and what does it not claim?*, you have what this guide needs.
- **Not a psychometric instrument.** It does not measure your intelligence or classify your style.
- **Not a Layer A criterion.** No Valkyrie is vetted on this guide; no role is denied for lack of it. It is a craft you learn, not a gate you pass.
- **Not complete in one reading.** The exercises are meant to be done again — on your own documents, on documents you review, on decisions you make.

---

## 6. Why It Matters

A boundary statement that is not anchored in argument is a wall without a gate. An audit block that does not distinguish the registers is a signature without a finding. A `[NEEDS_SPECIFICATION]` marker that is not respected is a guess wearing honesty's clothes.

The framework asks you to carry the documents — the Policy, the Charter, the boundary statements, the markers. It does not ask you to be a logician. It asks you to be able to say what a document claims, what it does not claim, and where the line runs.

That is the adapted craft. It is older than the framework. We have given it a place to stand.

> **Learning Note:** A claim is only as strong as the limit it names.
> Ask: *for the claim I am making, what am I refusing to assert?*

---

*End of Document — Version 1.0 — Final*
*Licensed under CC BY-NC-ND 4.0. See repository LICENSE for details.*
