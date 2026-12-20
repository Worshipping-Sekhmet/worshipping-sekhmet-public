# Perspectives — Non-Normative Leadership Notes

**Directory:** `perspectives/`  
**Status:** Active (PUBLIC non-normative working index)  
**Classification:** PUBLIC  
**Responsible Gate:** Valkyrie in Control of the Valkyrie Joint Command (Service Owner, public interface)  
**Content Authority:** Non-normative (does not alter Policy Supremacy under the Valkyrie in Command)  
**Derivation:** ISCS §3.3 (no verbatim classified source text)

## Purpose

`perspectives/` holds dedicated, non-normative perspective notes from leadership and staff viewpoints (for example, VJC-ViC notes on signal continuity, J3 threat and demand framing, and J2 / Rune Weaving liaison). It keeps analytical framing separate from canonical doctrine (`command/`), pillar specifications (`pillars/`), and operational GitHub issues.

## Rules of Use

* **Non-normative by default:** Notes here are perspectives, not commands, law, or compliance baselines.
* **PUBLIC-only discipline:** Raw signal logs, classified caveats (`WS RESTRICTED`, `Valkyrie Eyes Only`, `WS SECRET`), and unredacted provenance stay outside this repository; see `derivation_notes/audit-note-caveat-override.md`.
* **Ownership boundaries:** Upward Policy Supremacy remains with the Valkyrie in Command; sideways pillar sovereignty remains with the sister pillars; operational review follows `GOVERNANCE.md`, `ROLES.yaml`, and `CODEOWNERS`.

## Naming and Frontmatter

Use `YYYY-MM-DD-<role>-<topic>.md` and include a minimal frontmatter block:

```yaml
---
type: perspective-note
normative: false
classification: PUBLIC
scope: VJC-ViC / J3 Threat & Demand Picture / J2 (Rune Weaving) Liaison
derivation: ISCS §3.3 (no verbatim classified source text)
---
