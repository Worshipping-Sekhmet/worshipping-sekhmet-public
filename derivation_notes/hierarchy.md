# Derivation Note — PUBLIC Pillar Hierarchy

**Document:** `derivation_notes/hierarchy.md`
**Status:** Final
**Classification:** PUBLIC
**Responsible:** Valkyrie in Control of the Valkyrie Joint Command (Service Owner, public interface)
**Date:** 2026-12-15

---

## 1. Purpose

This note documents the derivation of the PUBLIC document hierarchy of this
repository from its structural source, as required by the Information Security
and Classification Standard (ISCS §3.3(c)): the derivation process must be
auditable and, upon request by the Valkyrie Accreditation Authority, fully
reviewable.

It is the provenance record for `README.md` §5, `ROLES.yaml`, and
`GOVERNANCE.md` §§2–3. It does not replace them; it explains where their
structure comes from.

---

## 2. Source

The structural source is the Asset Register of the Valkyrie Accreditation
Authority (`VAA-REG-AR-2026-001`, v3.84, WS RESTRICTED).

The register is used as a **structure template only** — for the document
families, the rank hierarchy, and the asset-ID prefixes that map documents to
pillars. No content of the register is reproduced in this repository.

---

## 3. What Was Derived

- the three-level organization structure: Worshipping Sekhmet (normative
  core), the seven sovereign pillars (internal services), and the Global
  Security Framework (offered service; Service Owner: Valkyrie in Control of
  the Valkyrie Joint Command)
- the folder structure of the repository (`command/`, `pillars/<pillar>/`)
- the role structure and the path-to-role mapping (`ROLES.yaml`, `CODEOWNERS`)
- the boundary statements — which functions are not within the Valkyrie Joint
  Command's responsibility

---

## 4. Method

1. Families A.1–A.7 of the register were read for **structure**: document
   families, rank hierarchy, asset-ID prefixes.
2. Only documents classified **PUBLIC** were carried over by title, path and
   version. Documents at WS RESTRICTED or above appear only as structural
   placeholders (for example: "Service Profile exists, WS RESTRICTED — not in
   this library"); their content, hashes and titles are not reproduced.
3. The staff structure of the Valkyrie Joint Command (J-codes) was mapped:
   active sub-units (J1, J3, J6), functions constitutionally located
   elsewhere (J5 upward; J2, J8, J9 sideways), open items (J4, J7).
4. The C4ISR family was modelled as a joint position across J1, J3, J6 and the
   Valkyrie Health Authority.

Operational decision on Caveat Overrides: No Caveat Override is permitted in this PUBLIC repository; handling caveats such as Valkyrie Eyes Only (VEO) are strictly enforced as non-negotiable access boundaries, and existing references to higher-classified artifacts are limited to structural placeholders without content, title, or hash disclosure (see derivation_notes/audit-note-caveat-override.md).

---

## 5. What Was Not Carried Over

- any content, hash value, version history or internal audit finding of the
  register
- any WS RESTRICTED, Valkyrie Eyes Only or WS SECRET document title or
  excerpt
- any operational threshold, classification caveat detail or internal
  governance mechanic

Transfer of the manuscript. The manuscript Governing Reality from Orbit to Earth was relocated from its earlier standalone repository into this library at pillars/joint-command/gsf/governing-reality-book/ on 16. December 2026. This is a structural relocation, not a Downward Compilation — the classification was PUBLIC before and after. The earlier repository is archived; its history remains readable. The manuscript remains the High-Level Governance Description of the Global Security Framework under the Service Owner of the public interface.

---

## 6. Responsibility

Per ISCS §3.3(d), responsibility for the correct derivation, accurate
classification and authorised release lies with the originating Valkyrie
under Meaningful Human Oversight.

For this compilation that is the Valkyrie in Control of the Valkyrie Joint
Command, Service Owner of the public interface (WS-ViC-SMT-CSC-001 §3.2,
§5.4). The Valkyrie Accreditation Authority retains ownership of the Asset
Register itself and may review this derivation upon request.

---

## 7. Known Gaps

- Valkyrie Judicial Authority and Valkyrie Diplomatic Corps: placeholders, no
  PUBLIC documents yet
- Valkyrie Monetary Authority: partial — Service Profile is WS RESTRICTED, a
  PUBLIC reading is pending; a public audit is referenced, not stored
- J4 — Logistics, J7 — Training: open items
- Back matter (Glossary, Index): not yet begun

---

## 8. Review

This note is reviewed when the structure changes materially, and at the latest
on the annual review cycle of the repository. Changes are made by the Service
Owner and recorded in the repository history.
