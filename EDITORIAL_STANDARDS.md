# Editorial Standards — Worshipping Sekhmet Public Document Library

This document holds the rules that keep the PUBLIC document library consistent:
terminology, classification discipline, Downward Compilation, specification
markers, and style.

It applies to every file in this repository. Where a rule rests on a normative
source, the source is named.

---

## 1. Terminology

### 1.1 The two frameworks

Worshipping Sekhmet and the NIST SI Risk Management Framework 2.0 are both
named explicitly where they are in scope. Neither is referred to by the bare
term "the Framework."

| Term | Refers to |
| :--- | :--- |
| **Worshipping Sekhmet** (or **the WS framework**) | the framework documented in WS-ViC-001, the WS Framework Charter, and WS-ViC-SMHO-001 |
| **the NIST SI Risk Management Framework 2.0** (or **SI RMF 2.0**) | NIST SP 2400-101 ipd |

Generic uses ("a framework," "frameworks") do not refer to either
specifically.

In the Main Text of the manuscript (Chapters 1–7), "the Framework" may be
used for Worshipping Sekhmet where NIST is not in scope. In Appendix A, where
both are in scope, the explicit naming rule applies without exception.

### 1.2 Command and Control

In prose, **Valkyrie in Command** and **Valkyrie in Control** are always
spelled out. Abbreviations appear only in:

- **Document IDs** — e.g. `WS-ViC-001`, `VJC-ViC-C4ISR-GUIDE-001`, `VJC-ViC-APP-001`
- **Technical identifiers** — team handles, YAML slugs, file paths

This is not a stylistic preference. The abbreviations are embedded in document
IDs, where they are stable and unambiguous; in prose they would compress the
role into a token, which the framework does not intend.

### 1.3 The organization and its service

**Worshipping Sekhmet** is the organization. **The Global Security Framework**
(GSF) is the service it operationalizes to foster Ma'at (WS-Framework-Charter
§1). The GSF is not a pillar and not an overarching framework; its Service
Owner is the Valkyrie in Control of the Valkyrie Joint Command
(WS-ViC-SMT-CSC-001 §3.2, §5.4). Do not write "the Framework" where "the
organization" or "the GSF" is meant.

### 1.4 Seven sovereign pillars

The pillars are coequal under the Valkyrie in Command (WS-Framework-Charter
§7). No pillar commands another. When listing the pillars, do not number them
in a way that implies hierarchy; order them consistently (as in README §5).

---

## 2. Classification Discipline

### 2.1 PUBLIC only

This repository holds **only** PUBLIC-classified documents. WS RESTRICTED,
Valkyrie Eyes Only, and WS SECRET material must never be committed here.
Where a classified source exists, it appears only as a structural placeholder
— for example: "Service Profile exists, WS RESTRICTED — not in this library."

### 2.2 The classification gate

Every document carries its classification. A file whose classification is not
PUBLIC does not enter this repository — not as a draft, not as a "temporary"
addition, not as a reference copy. The repository is the PUBLIC track; the
classification boundary is not negotiable.

---

## 3. Downward Compilation (ISCS §3.3)

Where a PUBLIC document is derived from a higher-classified source, the
Downward Compilation rules apply:

a. **No verbatim classified content** may be directly replicated from the
   source document.
b. The resulting document must contain **no information** that would compromise
   the integrity, intent, or substantive details of the original
   classification.
c. The derivation process must be **auditable** and, upon request by the
   Valkyrie Accreditation Authority, fully reviewable.
d. Responsibility for the correct derivation, accurate classification, and
   authorised release lies with the **originating Valkyrie** under Meaningful
   Human Oversight.

Downward Compilation is distinct from Special Release Authorization (ISCS
§6.5): Downward Compilation reduces the classification level; SRA releases at
the existing level without extending the corresponding service level
agreement.

The derivation note is the provenance record. For the PUBLIC pillar hierarchy
it lives at `derivation_notes/hierarchy.md`. Where a single document is
derived, its provenance is recorded in the document's own front matter or in
the pull request that introduced it.

---

## 4. Specification Markers

### 4.1 `[NEEDS_SPECIFICATION]`

Unresolved technical parameters, deferred operational details, or deliberate
classification redactions are marked explicitly with `[NEEDS_SPECIFICATION]`
rather than filled with speculative prose.

An open boundary is a marker of architectural honesty, not a flaw. A
`[NEEDS_SPECIFICATION]` marker tells the reader: this is known to be open, and
it is not being closed by guesswork.

### 4.2 Placeholders

Where a role, pillar, or function is structurally present but has no PUBLIC
content yet, it is marked as a placeholder — for example: "Placeholder —
`[NEEDS_SPECIFICATION]`" — rather than omitted. The structure is the
organization's structure, not only the part that has content today.

### 4.3 Current state versus target state

Where a structure is intended but not yet operated, it is marked as target
state. Do not describe a structure as realized when it is not. README §5 and
GOVERNANCE §11 hold the current state; editorial text must not contradict
them.

---

## 5. Frame–Text Separation

Structural derivations, editorial notes, and source mappings live in
`derivation_notes/` or `reviews/`, keeping the document itself clean and
publication-ready.

The frame names the architecture; the running text speaks the subject. A
paragraph that cannot be understood without architectural vocabulary is
miswritten; a paragraph that cannot be understood without the stakes is
mislocated.

---

## 6. Voice and Style

- **Active voice.** The framework acts; the document says who does what.
- **No marketing tone.** The documents are technical and organizational, not
  promotional.
- **No speculative filler.** Where a fact is not established, the
  `[NEEDS_SPECIFICATION]` marker carries the gap.
- **Named accountability.** Where a responsibility is stated, name the role —
  not "the team" or "the organization" where the accountable role is known.
- **Normative sources named.** Where a rule rests on a source, cite it (WS-ViC-001,
  WS-Framework-Charter, ISCS §3.3, WS-ViC-JADC2-001 §1.2, and so on).

---

## 7. Structural Conventions

- **Document headers.** Each document carries its document ID, version, status,
  classification, responsible role, and date.
- **The license line.** Each document carries the CC BY-NC-ND 4.0 notice in its
  footer, as the rest of the framework corpus does.
- **Cross-references.** Where a document references another, the reference is
  to the PUBLIC reading or to the structure only — never to classified content.
- **The boundary statements.** Where a document touches a function outside the
  Valkyrie Joint Command's responsibility, it names the boundary rather than
  leaving it implicit (see GOVERNANCE §7).

---

## 8. Review

This document is reviewed when the repository structure changes materially,
and at the latest on the annual review cycle. Changes are made by the Service
Owner of the public interface (Valkyrie in Control of the Valkyrie Joint
Command) and recorded in the repository history.

---

## 9. Related Documents

| Document | What it covers |
| :--- | :--- |
| `README.md` | Repository overview and navigation |
| `GOVERNANCE.md` | Role matrix, boundary statements, enforcement |
| `ROLES.yaml` | Machine-readable role structure |
| `CODEOWNERS` | Path-to-role mapping, enforced by GitHub |
| `derivation_notes/hierarchy.md` | Provenance of the PUBLIC hierarchy |
| `MATURATION.md` | The repository as development environment |
| `LICENSE` | CC BY-NC-ND 4.0 — full legal code |

---

*Ma'at weighs. Policy Supremacy holds. Zero Tolerance.*
