# STATE: Ryzentosh-ACPI

## 2026-12-09 — Workflow policy sync

- Instruction files now follow the central ADR-0007 workflow: this component thread is led by a Project Architect; implementation, testing, and independent review are delegated as scoped roles.
- Human issues stay in this component repository. AI-discovered cross-project issues are tracked in `ownback/Ryzentosh` and target this component.
- Driver plans requiring Apple behavior/interface knowledge need a reverse-engineering report before planning; fresh PR threads use concise handoffs.
- No product code, issue, PR, or hardware state was changed in this policy sync. Earlier state below is preserved as the component status snapshot.

Updated: 2026-11-27 by the Project Lead for issue #1 (claude-sonnet-5-5 / high).

## Phase
Research. `v0.1.0` (pre-release) is the ACPI line for Ryzentosh 0.1.0-alpha.

## Done
- Issue #1 closed: v0.1.0 released (3a32487) with the two `.aml` and `SHA256SUMS`. Docs PRs #6, #7 merged.
- 2026-12-07: release 0.1.0-alpha (control plane `docs/LLMs/RELEASE-0.1.md`): checked that v0.1.0's assets are byte-identical to Ryzentosh-EFI d079c0c (CPUR `da5bf6ea…2db4`, EC-USBX `f651e3f7…2d96`; `.dsl` = `src/`); EFI PROVENANCE already cites v0.1.0. **No v0.1.1 needed.** Sent to the EFI Lead. Parity review of the tables: `docs/LLMs/RELEASE-0.1-PARITY.md`.
- Reproducible build (iasl 20260930 pinned), CI with tamper tests, per-table justification, firmware evidence (BIOS 4005), backlog of candidate tables (none written). EC hide + `EC` + `USBX` stay in one table.

## In flight
Docs-only PR for the parity note and this STATE.

## Next step
- #5: the Omarchy session (bridge 0007) dumps the Linux ACPI table list and confirms our SSDTs are absent under Limine; the Orchestrator forwards the result, then close #5 with it.
- #3 (`PblkAddress` origin) and #4 (fake `EC` consumer, USBX values) stay open; neither changes bytes in 0.1.
- New tables only with evidence (BACKLOG.md).

## Blockers
None.
