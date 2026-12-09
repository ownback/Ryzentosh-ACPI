# Parity review of the two SSDTs for 0.1.0-alpha

Requested by the Root Orchestrator, 2026-12-07 (control plane `docs/LLMs/RELEASE-0.1.md`). Verdict: **both tables ship in 0.1 as they are** (no byte change, owner decision 2026-11-27). Nothing here blocks an alpha. These are the items that are not parity-clean or not proven, so the release notes can say so.

## Release facts

- Source of the release bytes: Ryzentosh-ACPI [v0.1.0](https://github.com/ownback/Ryzentosh-ACPI/releases/tag/v0.1.0) (pre-release, tag at 3a32487). Assets `SSDT-CPUR-B650EI.aml` (`da5bf6ea…2db4`), `SSDT-EC-USBX-B650EI.aml` (`f651e3f7…2d96`), `SHA256SUMS`.
- Ryzentosh-EFI d079c0c carries identical bytes and `.dsl` (checked 2026-12-07) and already cites v0.1.0 in its PROVENANCE. No v0.1.1 needed.

## Items

| Item | Parity status | Why | Tracking |
|---|---|---|---|
| `Device (EC)` with `_HID "ACID0001"` in SSDT-EC-USBX | **Not clean.** A stand-in with no hardware behind it; the HID is the Dortania/Acidanthera convention, not an Apple ID | A real Mac has a real EC device; the macOS consumer that needs the name is unidentified | #4. Release note: "fake EC stand-in, consumer under investigation" |
| Hiding the ASUS EC0 from macOS | Clean in intent (a Mac has no ASUS EC protocol); exact failure of leaving it visible not reproduced | Dortania method, running since 2026-11-18 | #4 |
| USBX values 5100/2100 mA | **Unverified against a real Mac.** Taken from the Dortania method ("Apple desktop values") | Not checked against a real Mac's `USBX` or Apple's code | #4 |
| `PblkAddress 0x810`, length 6 in SSDT-CPUR | **Unexplained constant.** Nothing in the firmware uses it | Believed to be Dortania's value, not rechecked | #3 |
| 24 legacy `Processor ()` objects | Clean: macOS enumerates CPUs through `Processor ()` objects | Hardware-specific: valid for exactly 24 threads and BIOS 4005's MADT; SMT off or another CPU needs a new table | documented in the CPUR page |
| `_OSI ("Darwin")` gating | Not a Mac behaviour (a Mac only ever runs macOS), but required here so Linux/Windows see unchanged firmware tables | Under Limine/Linux the tables are not loaded at all if OpenCore is not in the chain | #5 (bridge 0007 will confirm the tables are absent under Limine) |

## For the release notes

Say plainly: the two tables are macOS-only compatibility shims for this firmware; the fake `EC` device and the USBX values are known-unverified against a real Mac, tracked in ACPI#4; `PblkAddress` origin in ACPI#3.
