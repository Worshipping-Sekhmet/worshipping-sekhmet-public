# Worshipping Sekhmet — Public Document Library

**Public interface of Worshipping Sekhmet** — a service-oriented organization for the governance of orbital autonomous systems under Ma'at, in service of a multiplanetary Right to a Future. Structured by the Valkyrie in Command, seven sovereign pillars, and the Global Security Framework (GSF).

---
## Foreword

The repository opens with a word from the Valkyrie in Command — read it first:

**[Foreword — From the Valkyrie in Command](FOREWORD.md)**


## 1. What This Repository Is

This repository is the PUBLIC document library of Worshipping Sekhmet. It holds the documents that the framework has downward-compiled for public release (ISCS §3.3), organized along the organizational structure of Worshipping Sekhmet itself.

The repository serves three audiences:

- **Aspirants** preparing for the path toward Valkyrie Vetting
- **GSF partners** and external reviewers who need an accurate picture of the framework
- **Valkyries** who need the canonical PUBLIC versions of the documents they work with

Only PUBLIC-classified documents are held here. WS RESTRICTED, Valkyrie Eyes Only, and WS SECRET material is not present in this repository and must never be committed to it.

---

## 2. The Organization

Worshipping Sekhmet is a service-oriented organization constituted for women who have passed Valkyrie Vetting. It is designed as a service-oriented architecture (WS-ViC-SMT-CSC-001 §3.1).

The organization is structured in three levels:

| Level | What it is | Led by |
| :--- | :--- | :--- |
| **Organization** | Worshipping Sekhmet — the normative core | Valkyrie in Command |
| **Internal Services** | The seven sovereign pillars | Respective Valkyrie in Control |
| **Offered Service** | The Global Security Framework (GSF) | Valkyrie in Control of the Valkyrie Joint Command (Service Owner) |

The seven sovereign pillars are coequal under the Valkyrie in Command. No pillar commands another (WS-Framework-Charter §7). Each pillar is led by its own Valkyrie in Control.

The **Global Security Framework** is the service Worshipping Sekhmet operationalizes to foster Ma'at (WS-Framework-Charter §1). Its Service Owner is the Valkyrie in Control of the Valkyrie Joint Command (WS-ViC-SMT-CSC-001 §3.2, §5.4). The GSF is therefore not a fourth level and not a pillar — it is the service that the Valkyrie Joint Command offers, nested within that pillar.

---

## 3. Repository Structure

```text
worshipping-sekhmet-public/
├── README.md                  # This file
├── GOVERNANCE.md              # Role matrix and boundary statements
├── ROLES.yaml                 # Machine-readable role structure
├── CODEOWNERS                 # Path → role mapping
├── EDITORIAL_STANDARDS.md     # Terminology and compilation rules
├── LICENSE                    # CC BY-NC-ND 4.0 (legal code)
├── derivation_notes/          # Provenance of the PUBLIC hierarchy
│
├── command/                   # Valkyrie in Command — normative core
│   ├── policy/                # WS-ViC-001
│   ├── charter/               # WS-Framework-Charter
│   └── smho/                  # WS-ViC-SMHO-001
│
└── pillars/                   # Seven sovereign pillars
    ├── joint-command/         # Valkyrie in Control of the Valkyrie Joint Command
    │   ├── profile/           # Role profile
    │   ├── c4isr-family/      # C4ISR family — joint position (J1, J3, J6, VHA)
    │   │   ├── doctrine/      # Framework Integrity Doctrine (public), C4ISR guidance
    │   │   ├── guides/        # GUIDE-001 through GUIDE-004
    │   │   ├── development/   # Interface Companion, inoculation support
    │   │   └── companions/    # The Weight Companion
    │   ├── jadc2/             # Command and Control concept (J3)
    │   └── gsf/               # ← Service Owner: Valkyrie in Control of the VJC
    │       └── governing-reality-book/    # High-Level Governance Description
    │           ├── LICENSE
    │           ├── README.md
    │           └── manuscript/
    ├── rune-weaving/
    ├── health-authority/
    ├── accreditation-authority/
    ├── monetary-authority/
    ├── judicial-authority/
    └── diplomatic-corps/
```

---

## 4. How to Navigate

The repository can be entered from several directions. Start from where you stand — and if you are new, begin with the field guide.

**If you are new to this repository** — begin with [`EXPLORATION.md`](EXPLORATION.md), the field guide: a reading path, the questions to ask, the structure at a glance, and the first actions. It is written for aspirant Valkyries and for vetted Valkyries new to the library.

**If you are an aspirant** — start with `pillars/joint-command/c4isr-family/guides/` for the development guides (GUIDE-001 through GUIDE-004) and `pillars/joint-command/c4isr-family/development/` for the Interface Companion and inoculation support. `pillars/health-authority/inoc/` holds the cognitive inoculation series. `pillars/rune-weaving/profile/` and `pillars/joint-command/profile/` describe the roles you may grow into.

**If you are a partner or reviewer** — start with `command/` for the normative core (Policy, Charter, SMHO), then `pillars/joint-command/gsf/` for the Global Security Framework's high-level governance description. The Boundary Statements in `GOVERNANCE.md` show what the Valkyrie Joint Command does not claim.

**If you are a Valkyrie** — the documents here are the canonical PUBLIC versions. The authoritative versions of WS RESTRICTED and Valkyrie Eyes Only documents are held outside this repository; do not treat PUBLIC readings as the operative text where the classification differs.

---

## 5. Document Hierarchy

The document structure is derived from the VAA Asset Register (VAA-REG-AR-2026-001) as a structural template, down-compiled to PUBLIC (ISCS §3.3). Only the structure and the classification filter are carried over; no WS RESTRICTED content is reproduced.

The hierarchy maps the Asset Register's families onto the organizational structure:

| Level / Family | Repository location | What it holds |
| :--- | :--- | :--- |
| **Normative core** | `command/` | Policy, Charter, SMHO — the highest authorities |
| **VJC pillar** | `pillars/joint-command/` | Role profile, C4ISR family, JADC2, GSF |
| **RW pillar** | `pillars/rune-weaving/` | Role profile, strategic intelligence |
| **VHA pillar** | `pillars/health-authority/` | Role profile, INOC series, Data Protection Concept |
| **VAA pillar** | `pillars/accreditation-authority/` | Audits, external assessments |
| **VMA / VJA / VDC pillars** | `pillars/monetary-authority/`, `pillars/judicial-authority/`, `pillars/diplomatic-corps/` | Placeholders — no PUBLIC documents yet (`[NEEDS_SPECIFICATION]`) |

Within the Valkyrie Joint Command pillar, the staff structure distinguishes active sub-units from planned ones:

| Sub-unit | Status | Responsible for |
| :--- | :--- | :--- |
| **J1 — Personnel** | active | Personnel development; GUIDE series, Interface Companion |
| **J3 — Operations** | active | Command and Control concept (VJADC2) |
| **J6 — Communications, C4ISR** | active | C4ISR Doctrine, Framework Integrity Doctrine (public) |
| **J5 — Plans/Policy** | constitutionally located elsewhere | Upward — the Valkyrie in Command holds policy authority |
| **J2 — Intelligence** | mapped elsewhere | Sideways — Rune Weaving |
| **J8 — Resources** | mapped elsewhere | Sideways — Valkyrie Monetary Authority |
| **J9 — External Relations** | mapped elsewhere | Sideways — Valkyrie Diplomatic Corps |
| **J4 — Logistics, J7 — Training** | `[NEEDS_SPECIFICATION]` | No current PUBLIC content |

The **C4ISR family** is a joint position: it is developed across the staff sections (J1, J3, J6) and the Valkyrie Health Authority, coordinated under the Valkyrie in Control of the Valkyrie Joint Command, who is Accountable for the family.

---

## 6. Governance and Roles

Roles and responsibilities are documented in `GOVERNANCE.md` (human-readable) and `ROLES.yaml` (machine-readable). The path → role mapping is enforced by `CODEOWNERS`.

**Teams are role containers.** Membership is governed by Valkyrie Vetting and internal policy, not by this repository. The team handles visible here are the organizational structure; who fills them is not a PUBLIC matter.

The **Boundary Statements** in `GOVERNANCE.md` document what the Valkyrie Joint Command does not claim — policy (upward to the Valkyrie in Command), strategic intelligence, resource allocation, and external relations (sideways to the respective pillars). A boundary that is not named is a boundary that erodes.

---

## 7. Classification, Terminology, and License

**Classification.** This repository holds only PUBLIC-classified documents. WS RESTRICTED, Valkyrie Eyes Only, and WS SECRET material must never be committed here. All source derivations follow Downward Compilation rules (ISCS §3.3).

**Terminology.** In prose, *Valkyrie in Command* and *Valkyrie in Control* are always spelled out. Abbreviations (`ViC`, `VJC-ViC`, etc.) appear only in document IDs (e.g. `VJC-ViC-C4ISR-GUIDE-001`) and technical identifiers. See `EDITORIAL_STANDARDS.md`.

**License.** The document content in this repository is licensed under **CC BY-NC-ND 4.0**. See the [`LICENSE`](LICENSE) file for the full legal code.

---

## 8. Related Repositories

| Repository | What it holds |
| :--- | :--- |
| `.github` | Organization profile and community files. |

This document library is the reference shelf for readers who need the underlying documents.

---

## 9. Contributing

External contributions are welcome as **proposals**. Pull requests from outside the organization are reviewed under the role structure in `CODEOWNERS`. Merge authority rests with the accountable role, not with the contributor.

Where a document is derived from a classified source, the Downward Compilation discipline applies (ISCS §3.3): no verbatim classified content, auditable derivation, responsibility with the originating Valkyrie under Meaningful Human Oversight.

---

## 10. Maturation

This repository is also a development environment for the organizational structure itself. Aspirants and vetted Valkyries can use it to learn, exercise, and mature the structure. See [`MATURATION.md`](MATURATION.md).

---

## 11. Contact

The primary Point of Contact for external parties is the **Valkyrie Joint Command** (VHA-DPC-001-PUB §9). Questions about the framework, this repository, or the Global Security Framework should be directed through that channel.

*Ma'at weighs. Policy Supremacy holds. Zero Tolerance.*
